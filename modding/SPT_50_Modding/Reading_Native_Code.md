---
title: Reading the Game's Native Code
description: Name the game's functions in IDA or Ghidra, read them yourself or let an AI read them through MCP
published: true
date: 2026-12-15T00:00:00.000Z
tags: modding
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

> This page applies to SPT version `5.0`
{.is-info}

On SPT 5.0 the game's code only exists as native code in `GameAssembly.dll`. The interop assemblies give you names and signatures, UnityExplorer shows live values, and the 4.1 client shows how things used to work. To know what a method does in this build, you have to read the native code.

You can follow that code once the functions have names. This page puts the names into IDA or Ghidra. After that you read the code yourself, or connect an AI assistant to the disassembler through MCP and ask it questions.

Only analyse the files of your own install. Do not share the databases, dumps or decompiled code you produce. They are derived from the game.

## Picking a tool

| Tool | Cost | Notes |
|---|---|---|
| [Ghidra 12.1.4](https://github.com/NationalSecurityAgency/ghidra/releases/tag/Ghidra_12.1.4_build) | Free | Includes a decompiler and needs JDK 21. GhidraMCP does not support Ghidra 12.2 yet |
| [IDA Pro](https://hex-rays.com/ida-pro) | Paid | Faster analysis and a better decompiler. The MCP servers below need IDA Pro, not IDA Free |

`GameAssembly.dll` is about 124 MB. Expect a database of well over a gigabyte with either tool.

## Step 1: Dump the dummy assemblies

BepInXDX can save Cpp2IL dummy assemblies while it generates the interop. Their method bodies are empty, but every method carries its address in `GameAssembly.dll` and every field its offset inside the object.

1. Start the game through the SPT launcher at least once, so the install is complete.
2. Open `[game folder]\BepInEx\config\BepInEx.cfg` and set `DumpDummyAssemblies = true` under `[IL2CPP]`.
3. Delete the folder `[game folder]\BepInEx\interop`. BepInEx only dumps while it regenerates the interop.
4. Start the game and wait for the main menu. The dummies are now in `[game folder]\BepInEx\dummy`.

Do this again after every client update. Addresses change with every build.

## Step 2: Export the names

Save this as `ExportNames.cs` in an empty folder. It needs the .NET 10 SDK, which runs a single `.cs` file without a project.

```csharp
#:package Mono.Cecil@0.11.6

using System.Globalization;
using System.Text;
using Mono.Cecil;

if (args.Length != 2)
{
    Console.Error.WriteLine("usage: dotnet run ExportNames.cs -- <BepInEx\\dummy folder> <output folder>");
    return 1;
}

var resolver = new DefaultAssemblyResolver();
resolver.AddSearchDirectory(args[0]);
var methods = new List<(ulong Rva, string Name)>();
var fields = new List<string>();

foreach (var path in Directory.GetFiles(args[0], "*.dll"))
{
    using var module = ModuleDefinition.ReadModule(path, new ReaderParameters { AssemblyResolver = resolver });
    foreach (var type in module.GetTypes())
    {
        var typeName = Clean(type.FullName);
        foreach (var method in type.Methods)
        {
            var rva = Named(method, "AddressAttribute", "RVA");
            if (rva != null)
            {
                methods.Add((ulong.Parse(rva[2..], NumberStyles.HexNumber), $"{typeName}$${Clean(method.Name)}"));
            }
        }

        foreach (var field in type.Fields)
        {
            var offset = Named(field, "FieldOffsetAttribute", "Offset");
            if (offset != null)
            {
                fields.Add($"{typeName}\t{offset}\t{field.Name}\t{field.FieldType.Name}");
            }
        }
    }
}

Directory.CreateDirectory(args[1]);
File.WriteAllLines(Path.Combine(args[1], "methods.tsv"), methods.OrderBy(m => m.Rva).Select(m => $"{m.Rva:X}\t{m.Name}"));
File.WriteAllLines(Path.Combine(args[1], "fields.tsv"), fields);
Console.WriteLine($"{methods.Count} methods, {fields.Count} fields");
return 0;

// Cpp2IL writes the address and offset as named string arguments, for example [Address(RVA = "0x250E9F0")]
static string? Named(ICustomAttributeProvider member, string attribute, string argument)
{
    var found = member.CustomAttributes.FirstOrDefault(a => a.AttributeType.Name == attribute);
    return found?.Fields.Concat(found.Properties).FirstOrDefault(a => a.Name == argument).Argument.Value as string;
}

// IDA and Ghidra reject spaces and brackets in names, and Ghidra reads a colon as a namespace separator
static string Clean(string name)
{
    var builder = new StringBuilder(name.Length);
    foreach (var c in name)
    {
        builder.Append(char.IsLetterOrDigit(c) || c is '_' or '.' or '$' ? c : c == '/' ? '.' : '_');
    }

    return builder.ToString();
}
```

Run it:

```
dotnet run ExportNames.cs -- "C:\Games\SPT-5.0-BE\BepInEx\dummy" names
```

It writes two files to the `names` folder:

- `methods.tsv` has the address and name of every method, about 205,000 of them. Names look like `EFT.Player$$OnDead`, with nested types joined by a dot.
- `fields.tsv` lists every field with its type, offset, name and field type. You will use it to turn `a1 + 0x58` into a field name.

## Step 3: Name the functions

Copy `GameAssembly.dll` out of the game folder first, for example to `C:\native`, and put the `names` folder next to it. IDA writes its database next to the file it opens, and you do not want a gigabyte of database in your install.

### IDA

1. Open the copy of `GameAssembly.dll` and accept the defaults.
2. Wait until auto analysis finishes. The indicator at the bottom left reads `idle`.
3. Save this as `apply_names.py`, then run it with `File` > `Script file` and pick `methods.tsv`:

```python
import ida_auto
import ida_funcs
import ida_kernwin
import ida_name
import idaapi

path = ida_kernwin.ask_file(0, "methods.tsv", "Select methods.tsv from ExportNames")
groups = {}
with open(path, encoding="utf-8") as tsv:
    for line in tsv:
        parts = line.rstrip("\n").split("\t")
        if len(parts) == 2:
            groups.setdefault(int(parts[0], 16), []).append(parts[1])

base = idaapi.get_imagebase()
ida_auto.enable_auto(False)
for rva, names in groups.items():
    ea = base + rva
    if ida_funcs.get_func(ea) is None:
        ida_funcs.add_func(ea)
    ida_name.set_name(ea, names[0], ida_name.SN_NOWARN | ida_name.SN_NOCHECK | ida_name.SN_FORCE)
    # Identical methods share one body, so one address can stand for hundreds of names
    if len(names) > 1:
        func = ida_funcs.get_func(ea)
        if func is not None:
            ida_funcs.set_func_cmt(func, "Shared by %d methods: %s" % (len(names), ", ".join(names[:10])), True)
ida_auto.enable_auto(True)
print("Named %d addresses from %d methods" % (len(groups), sum(len(n) for n in groups.values())))
```

4. Save the database.

### Ghidra

Ghidra's own analysis can take hours on this file. You do not need it, because the script below decodes the methods itself. The whole run takes about five minutes.

1. Install [JDK 21](https://adoptium.net/temurin/releases/?version=21) and unpack [Ghidra 12.1.4](https://github.com/NationalSecurityAgency/ghidra/releases/tag/Ghidra_12.1.4_build).
2. Save this as `ApplyNames.java` next to your copy of `GameAssembly.dll`:

```java
// Names and decodes IL2CPP methods from the methods.tsv that ExportNames writes
// @category SPT
import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

import ghidra.app.cmd.function.CreateFunctionCmd;
import ghidra.app.script.GhidraScript;
import ghidra.program.model.address.Address;
import ghidra.program.model.listing.Function;
import ghidra.program.model.symbol.SourceType;
import ghidra.util.exception.DuplicateNameException;

public class ApplyNames extends GhidraScript {
    // Otherwise Ghidra analyses every change, which can take hours on this file
    @Override
    public AnalysisMode getScriptAnalysisMode() {
        return AnalysisMode.DISABLED;
    }

    @Override
    protected void run() throws Exception {
        File file = askFile("Select methods.tsv from ExportNames", "Apply");
        Map<Long, List<String>> groups = new LinkedHashMap<>();
        for (String line : Files.readAllLines(file.toPath(), StandardCharsets.UTF_8)) {
            String[] parts = line.split("\t");
            if (parts.length == 2) {
                groups.computeIfAbsent(Long.parseLong(parts[0], 16), key -> new ArrayList<>()).add(parts[1]);
            }
        }

        Address base = currentProgram.getImageBase();
        int named = 0;
        monitor.initialize(groups.size());
        for (Map.Entry<Long, List<String>> entry : groups.entrySet()) {
            monitor.checkCancelled();
            monitor.incrementProgress(1);
            Address address = base.add(entry.getKey());
            List<String> names = entry.getValue();
            if (getInstructionAt(address) == null) {
                disassemble(address);
            }
            Function function = getFunctionAt(address);
            if (function == null) {
                function = createFunction(address, null);
            }
            if (function == null) {
                continue;
            }

            try {
                function.setName(names.get(0), SourceType.USER_DEFINED);
            } catch (DuplicateNameException e) {
                function.setName(names.get(0) + "_" + address, SourceType.USER_DEFINED);
            }

            // Identical methods share one body, so one address can stand for hundreds of names
            if (names.size() > 1) {
                setPlateComment(address, "Shared by " + names.size() + " methods: "
                    + String.join(", ", names.subList(0, Math.min(10, names.size()))));
            }
            named++;
        }

        // Most functions are still one byte long here. Ghidra only finds the callers of a method when those have their full length
        monitor.initialize(currentProgram.getFunctionManager().getFunctionCount());
        for (Function function : currentProgram.getFunctionManager().getFunctions(true)) {
            monitor.checkCancelled();
            monitor.incrementProgress(1);
            if (function.getBody().getNumAddresses() == 1) {
                if (getInstructionAt(function.getEntryPoint()) == null) {
                    disassemble(function.getEntryPoint());
                }
                CreateFunctionCmd.fixupFunctionBody(currentProgram, function, monitor);
            }
        }
        println("Named " + named + " of " + groups.size() + " addresses");
    }
}
```

3. Open a terminal in Ghidra's `support` folder and run this with your own paths:

```
.\analyzeHeadless C:\native EFT -import C:\native\GameAssembly.dll -noanalysis -scriptPath C:\native -postScript ApplyNames.java C:\native\names\methods.tsv
```

4. Look for `Named 151796 of 151797 addresses` near the end of the output. The numbers change with each client build, but the two should be about the same.
5. Start Ghidra with `ghidraRun.bat`, open the project `C:\native\EFT.gpr` and double-click `GameAssembly.dll`. Choose `No` when Ghidra asks whether to analyse it.

After a client update, run the command again with a new project name in place of `EFT`.

## Reading the code yourself

Jump to a function by name, for example `EFT.Player$$OnDead`, and open the decompiler. IL2CPP output follows a few patterns.

- **Parameters.** An instance method gets `this` as its first parameter, usually shown as `a1` or `param_1`. Every method also gets a hidden `MethodInfo*` as its last parameter, which you can ignore.
- **Fields.** `*(_QWORD *)(a1 + 0x58)` reads the field at offset `0x58` of `this`. Search `fields.tsv` for the type and that offset. Inherited fields are listed under the base class, so check the parents too.
- **Null checks.** `if (!v5) sub_XXXXXX();` right before a dereference is IL2CPP's null check. That call throws the `NullReferenceException` you see in logs.
- **Virtual calls.** A call through `*(_QWORD *)a1 + 0x3D8` reads a slot from the object's class, so the decompiler cannot name it. Check which virtual methods the type has in the interop, and which subclasses override them.
- **Write barriers.** Bit operations, `_InterlockedCompareExchange64` or Ghidra's `LOCK();` and `UNLOCK();` right after storing a reference mark the store for the garbage collector. Skip them.
- **Metadata setup.** A call that takes the address of a global near the start of a function initialises type information once. Skip it too.
- **Types and strings** show up as bare globals, `qword_` in IDA and `DAT_` in Ghidra. The dummy assemblies only name methods and fields.

Check these before you patch something. Your IDE [warns](/modding/NuGet_Packages#warnings-in-your-ide) about the first two as well:

- **Is the method shared?** A `Shared by N methods` comment means identical methods share this body. Your patch would run for them too (`SPT0003`).
- **Is it inlined?** List the references to the function. If a small function has none, the compiler has most likely copied it into the functions that call it, and the game never runs your patch (`SPT0001`).
- **Who writes this field?** Search the code for the field's offset in functions of that type and its subclasses. This takes a long time by hand, so leave it to an AI assistant if you use one.

## Letting an AI read it

An MCP server connects an AI assistant such as Claude Code, Codex, Cursor or VS Code to your running disassembler. The assistant can then decompile functions, follow references and read memory itself, and you ask it questions in plain language. Apply the names first as without them the assistant only sees addresses.

### IDA

- The [Hex-Rays IDA MCP server](https://github.com/HexRaysSA/ida-mcp) is the official one. It needs IDA 9.4 or newer, Git and [uv](https://docs.astral.sh/uv/). Run `uvx ida-hcli mcp install`, which installs the IDA plugin and offers to set up your assistant.
- [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) is a community server for IDA Pro 8.3 and newer. Its author now recommends the official server.

### Ghidra

[GhidraMCP](https://github.com/LaurieWired/GhidraMCP) works with the free Ghidra. Release 2.0 is for Ghidra 12.1.4 and needs Git and [uv](https://docs.astral.sh/uv/).

1. Download `GhidraMCP-release-2-0.zip` from its [release page](https://github.com/LaurieWired/GhidraMCP/releases/tag/2.0) and unpack it.
2. Open `File` > `Install Extensions` in Ghidra, click the `+` and pick the `ghidra_12.1.4_PUBLIC_20261010_GhidraMCP.zip` you just unpacked. Restart Ghidra.
3. Open `GameAssembly.dll` and enable `GhidraMCPPlugin` under `File` > `Configure` > `Developer`.
4. Open `http://127.0.0.1:8080/health` in your browser. The plugin runs when you see `"status":"ok"`.
5. Register the server with your assistant. For Claude Code:
   ```
   claude mcp add ghidra -- uvx --from git+https://github.com/LaurieWired/GhidraMCP ghidra-mcp --ghidra-server http://127.0.0.1:8080/
   ```

These projects change often. If a step here no longer matches, follow the project's own README.

### Asking good questions

Tell the assistant where `fields.tsv` and the interop assemblies are, then ask about specific functions. A binary this size is too big for a request such as "explain the game".

- "Decompile `EFT.Player$$OnDead`. List every field it reads or writes, named from `fields.tsv`, and every method it calls."
- "Is `EFT.GameWorld$$OnGameStarted` called directly anywhere, or only through its vtable slot?"
- "I want my mod to stop bots from opening doors. Find the method that decides whether a bot opens a door and tell me what to patch and why."
- "Compare this function with the 4.1 version in `Assembly-CSharp.dll` and list what changed."

Check what it tells you, because assistants get offsets wrong and don't notice. Ask for the addresses behind each claim and look at the important ones yourself. Save your database before you let it rename or retype anything, and test the patch it suggests in game.

### Without a disassembler

You can answer many questions without native code. Give an AI coding assistant the interop assemblies for names and signatures, the decompiled 4.1 `Assembly-CSharp.dll` for logic, and `fields.tsv` for layout. It can often suggest where to patch. BSG changed some areas a lot since the 4.1 client, so confirm the logic in game or in the native code.

# See also
[SPT 5.0 Modding](/modding/SPT_50_Modding)
