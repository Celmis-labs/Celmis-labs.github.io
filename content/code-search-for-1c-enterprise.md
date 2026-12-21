Celmis reads a 1C:Enterprise configuration dump into the same code graph it builds for other languages: BSL modules, their procedures and functions, the calls between them, the metadata objects, and which methods read and write each register, catalog and document. You can then search it, ask questions about it with file and line citations, and query it from a coding agent over MCP. It runs on your own server, and 1C joined the graph in release 3.1.10.

## What is parsed

**Modules.** `.bsl` modules and OneScript `.os` files. Procedures and functions become symbols, with:

- Russian or English keywords, case-insensitive;
- the `Async` prefix and the `Export` flag;
- the compiler directives above the header, such as `&AtServer`;
- the comment block above the header as the docstring.

A method is named `<Module>.<Method>`. The module name comes from where the file sits in the dump, and both layouts are understood:

```text
Designer dump   <Type>/<Object>/Ext/<Kind>.bsl          Catalogs.Items.ObjectModule
                CommonModules/<Name>/Ext/Module.bsl     <Name>
EDT layout      src/<Type>/<Object>/<Kind>.bsl
                src/CommonModules/<Name>/Module.bsl
anything else   the file stem
```

**Calls.** Calls inside a module, `CommonModule.Method(` and `Manager.Object.Method(` become call edges. BSL names are matched case-insensitively.

**Metadata.** Each object of a Designer configuration dump, such as `Catalogs/<Object>.xml`, documents, registers, reports, enums and subsystems, is a symbol named `<Type>.<Object>`. Its docstring holds the object's synonyms in every language of the file, plus its fields. A module is linked to the object it belongs to, a method to each data object its code or query text names, and a subsystem to its content.

**Data flow.** Since release 3.1.13 the graph has READS and WRITES edges from a method to the registers, catalogs and documents its statements touch, each with the statement's line. Reads come from query tables (FROM and JOIN; a virtual table or a tabular section counts as its object) and manager calls. Writes come from register movements, record sets, objects written through a variable, and constants set.

One detail differs from the other languages. BSL has no tree-sitter grammar in the language pack Celmis uses, so the BSL reader works on the text line by line. No model takes part in building the graph either way.

## Index a configuration and check what was read

Connect the repository that holds the dump like any other, or upload it as an archive. Then see what parsed:

```bash
docker compose exec api analyzer graph-stats <repo>
```

A repository indexed before 3.1.10 gets the 1C graph on its next full index. One indexed before 3.1.13 needs a reindex for data flow.

## Search it

The search tools answer for a method, an object, and the `CommonModule.Method` spelling a caller writes.

- `find` matches a synonym too.
- `read_symbol` and `refs` take a short or a full name. `Post` alone is every method of that name. `Documents.Acme.ObjectModule.Post` is that one method.
- `refs` takes four extra modes for data: `reads` and `writes` go from a method to objects, `readers` and `writers` from an object to methods. A file the caller may not see shows on neither end.

These tools are part of the MCP endpoint, so a coding agent can use them. See [an MCP server for your codebase](/mcp-server-for-codebase/).

## Ask questions in the users' words

Questions work from the web chat, from `ask` over MCP, and from the command line:

```bash
docker compose exec api analyzer ask "<question>"
```

Over a 1C repository the question's words are matched against every symbol's name, docstring and signature, so against metadata synonyms too. They are matched as stems that ignore case endings and the differences between Russian and Ukrainian spelling. When a model is reachable, one short call restates the words in the language of the repository's identifiers. A question in one language can therefore reach code named in another.

The matched method bodies go first into the prompt as line-ranged excerpts. A matched object or module is expanded into its methods, and the best methods' callees are followed within a character budget. Rows are filtered by the asker's access before they are scored.

## Check a file that is in no repository

A 1C task often arrives with one file: an external report somebody changed, or a `Form.bin` from a colleague's dump. The tool `inspect_external` checks such a file against a configuration. It accepts `.erf`, `.epf` and `Form.bin`.

It first hands out a one-time upload link, valid 15 minutes, and the command for it:

```bash
curl -sS -F "file=@Report.erf" <link>
```

The upload answers a handle. Then:

```text
inspect_external(file="<handle>")
inspect_external(file="<handle>", repo="<configuration>")
```

The first call says what the file holds: its kind, name, synonym, modules, ordinary forms with their event handlers, and templates.

The second adds a comparison with the configuration:

- the counterpart object by name, and a diff by procedure of the object module and each form module;
- change markers, meaning task ids like `ABC-123` in comments with their dates, and a verdict: same, older, newer, diverged, or a guess by dates;
- static checks: block balance, calls of the module's own procedures and of common modules (exists, exported, number of arguments), metadata objects named in code and queries, enum values and predefined items, query fields, form handlers, templates and areas.

The web app has the same check as a "Check a file" tab on the chats page and the agent page. The report downloads as PDF, DOCX or Markdown. Every table, number, name and code excerpt comes from the check. A model is optional and only words the explanations.

An upload is kept 24 hours, at most 20 per person and 20 MB each, readable by its uploader only, and never indexed.

## What it does not do

- It does not run 1C code. Every answer of `inspect_external` says "static check: nothing was run", and a clean report is not proof that the code works.
- It does not check managed forms or data composition schemas yet.
- It does not read a compiled or protected module. Such a module is reported as having no code.
- It does not document metadata objects for the EDT format. The documentation describes metadata symbols for a Designer dump, and module names for both layouts.
- It does not link a 1C configuration to other repositories by contract. Contract links cover HTTP routes and packages in Python, TypeScript and JavaScript, Go and Java. Across repositories, lookups match names. See [cross-repository code search](/cross-repository-code-search/).

## FAQ

### Can I ask about an object by the name users see?

Yes. Synonyms from the metadata are part of each object's symbol, so search and questions match them.

### Which dump format should I commit?

Module code is read from both a Designer dump and an EDT project. Metadata objects with synonyms and fields are documented for the Designer dump.

### Is 1C support a paid feature?

No. It is listed with the other parsed languages, and the licensed features are single sign-on, review analytics and making a repository share. Celmis is free for up to five people, and plans are on the [pricing page](/pricing/).

Installation is in the [guide](/docs/guide/#quick-start). The wider picture is on [code intelligence platform](/code-intelligence-platform/), and a closed network setup on [air-gapped AI code review](/air-gapped-ai-code-review/). More pages like this are under [guides](/guides/).
