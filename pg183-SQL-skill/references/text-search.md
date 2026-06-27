# Text Search Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-<cmd>.html

---

## CREATE TEXT SEARCH CONFIGURATION

**Purpose**: Define a new text search configuration (binds a parser + dictionary mappings)

### Synopsis
```sql
CREATE TEXT SEARCH CONFIGURATION name (
    PARSER = parser_name
  | COPY = source_config
)
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the text search configuration to create (can be schema-qualified) |
| `parser_name` | The text search parser to use for this configuration (splits text into tokens) |
| `source_config` | Name of an existing text search configuration to copy (parser + mappings) |

### Key Constraints
- `PARSER` and `COPY` are **mutually exclusive**: copying a configuration also copies its parser selection.
- If only `PARSER` is given, the new configuration has **no mappings** and will ignore all words; use `ALTER TEXT SEARCH CONFIGURATION` to add `ADD MAPPING` entries before it is useful.
- A configuration = **parser** (tokenization) + **dictionary mappings** (token-type → dictionary list). The dictionaries reduce tokens to lexemes for `tsvector`.
- Created in current schema unless schema-qualified; creator becomes owner.
- FTS pipeline (aligned with `testing/domains/full-text-search.md`): document → parser (tokens) → dictionary (lexemes) → `tsvector`; the active configuration is selected by `default_text_search_config` or passed explicitly to `to_tsvector(config, ...)`.
- **PG18 change**: full text search now uses the cluster's default collation provider (previously fixed to libc). Indexes over `tsvector` may need `REINDEX` after a major-version upgrade — see `maintenance.md`.
- Not in the SQL standard.

### Examples
```sql
-- Create a configuration bound to a parser; mappings added later via ALTER
CREATE TEXT SEARCH CONFIGURATION my_config ( PARSER = my_parser );

-- Copy an existing configuration (parser + all mappings carried over)
CREATE TEXT SEARCH CONFIGURATION my_english ( COPY = english );
```

---

## ALTER TEXT SEARCH CONFIGURATION

**Purpose**: Change the definition of a text search configuration (mappings, name, owner, schema)

### Synopsis
```sql
ALTER TEXT SEARCH CONFIGURATION name
    ADD MAPPING FOR token_type [, ... ] WITH dictionary_name [, ... ]
ALTER TEXT SEARCH CONFIGURATION name
    ALTER MAPPING FOR token_type [, ... ] WITH dictionary_name [, ... ]
ALTER TEXT SEARCH CONFIGURATION name
    ALTER MAPPING REPLACE old_dictionary WITH new_dictionary
ALTER TEXT SEARCH CONFIGURATION name
    ALTER MAPPING FOR token_type [, ... ] REPLACE old_dictionary WITH new_dictionary
ALTER TEXT SEARCH CONFIGURATION name
    DROP MAPPING [ IF EXISTS ] FOR token_type [, ... ]
ALTER TEXT SEARCH CONFIGURATION name RENAME TO new_name
ALTER TEXT SEARCH CONFIGURATION name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER TEXT SEARCH CONFIGURATION name SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Existing text search configuration (optionally schema-qualified) |
| `token_type` | A token type emitted by the configuration's parser |
| `dictionary_name` | Text search dictionary consulted for the specified token type(s); if multiple, consulted in listed order |
| `old_dictionary` | Dictionary to be replaced in the mapping |
| `new_dictionary` | Dictionary substituted for `old_dictionary` |
| `new_name` | New name of the configuration |
| `new_owner` | New owner of the configuration |
| `new_schema` | New schema for the configuration |

### Key Constraints
- `ADD MAPPING FOR` errors if a mapping already exists for any of the token types; `ALTER MAPPING FOR` first removes existing mappings for those types.
- `ALTER MAPPING REPLACE` substitutes `new_dictionary` for `old_dictionary` for all mappings (no `FOR`) or only the specified token types (`FOR`).
- `DROP MAPPING` ignores tokens of those types; errors if no mapping exists unless `IF EXISTS` is given.
- Must be the **owner** of the configuration.
- Token types must be ones the bound parser actually emits; mismatched token types silently never match.
- Not in the SQL standard.

### Examples
```sql
-- Replace the english dictionary with swedish wherever english is used
ALTER TEXT SEARCH CONFIGURATION my_config
    ALTER MAPPING REPLACE english WITH swedish;

-- Install dictionaries for specific token types
ALTER TEXT SEARCH CONFIGURATION my_config
    ADD MAPPING FOR asciiword, word WITH english_ispell, swedish;
```

---

## DROP TEXT SEARCH CONFIGURATION

**Purpose**: Remove an existing text search configuration

### Synopsis
```sql
DROP TEXT SEARCH CONFIGURATION [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the configuration does not exist; issue a notice instead |
| `name` | Existing text search configuration (optionally schema-qualified) |
| `CASCADE` | Automatically drop objects that depend on the configuration (e.g. indexes referencing it in `to_tsvector` calls) |
| `RESTRICT` | Refuse to drop if any objects depend on it (default) |

### Key Constraints
- Must be the **owner** of the configuration.
- Fails if existing indexes reference the configuration in `to_tsvector` calls; add `CASCADE` to drop those indexes too. GIN/GiST indexes on `tsvector` columns are the common dependent objects.
- `RESTRICT` is the default.

### Examples
```sql
DROP TEXT SEARCH CONFIGURATION my_english;

-- Force-drop, cascading to dependent indexes
DROP TEXT SEARCH CONFIGURATION my_english CASCADE;
```

---

## CREATE TEXT SEARCH DICTIONARY

**Purpose**: Define a new text search dictionary (instantiates a template with options)

### Synopsis
```sql
CREATE TEXT SEARCH DICTIONARY name (
    TEMPLATE = template [, option = value [, ... ]]
)
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the text search dictionary to create (can be schema-qualified) |
| `template` | Name of the text search template that defines the basic behavior (provides the underlying functions) |
| `option` | Name of a template-specific option to set |
| `value` | Value for a template-specific option; quote it if not a simple identifier or number |

### Key Constraints
- A dictionary is an **instantiation of a template** with options; the template supplies the `init`/`lexize` functions that do the real work (reducing tokens to lexemes).
- Options can appear in any order.
- Created in current schema unless schema-qualified; creator becomes owner (dictionary creation is **not** privileged — only template/parser creation requires superuser).
- Dictionary types include simple, synonym, thesaurus, ispell, snowball (see `testing/domains/full-text-search.md`).
- Not in the SQL standard.

### Examples
```sql
-- Snowball-based dictionary with a nonstandard stop-word list
CREATE TEXT SEARCH DICTIONARY my_russian (
    template = snowball,
    language = russian,
    stopwords = myrussian
);
```

---

## ALTER TEXT SEARCH DICTIONARY

**Purpose**: Change the definition of a text search dictionary (options, name, owner, schema)

### Synopsis
```sql
ALTER TEXT SEARCH DICTIONARY name ( option [ = value ] [, ... ] )
ALTER TEXT SEARCH DICTIONARY name RENAME TO new_name
ALTER TEXT SEARCH DICTIONARY name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER TEXT SEARCH DICTIONARY name SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Existing text search dictionary (optionally schema-qualified) |
| `option` | Name of a template-specific option to set |
| `value` | New value for the option; if `= value` omitted, the previous setting is removed (default applies) |
| `new_name` | New name of the dictionary |
| `new_owner` | New owner of the dictionary |
| `new_schema` | New schema for the dictionary |

### Key Constraints
- Must be the **owner** of the dictionary.
- Template-specific options can appear in any order.
- Omitting `= value` **removes** the option (reverts to default).
- Trick: `ALTER TEXT SEARCH DICTIONARY name ( dummy );` forces existing sessions to **re-read configuration files** (stop-word lists, thesaurus files, etc.) — useful after editing those files on disk, since sessions otherwise cache them.
- Not in the SQL standard.

### Examples
```sql
-- Change the stop-word list for a Snowball dictionary
ALTER TEXT SEARCH DICTIONARY my_dict ( StopWords = newrussian );

-- Change language to dutch and remove the stopword option entirely
ALTER TEXT SEARCH DICTIONARY my_dict ( language = dutch, StopWords );

-- Force sessions to re-read dictionary config files (no real change)
ALTER TEXT SEARCH DICTIONARY my_dict ( dummy );
```

---

## DROP TEXT SEARCH DICTIONARY

**Purpose**: Remove an existing text search dictionary

### Synopsis
```sql
DROP TEXT SEARCH DICTIONARY [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the dictionary does not exist; issue a notice instead |
| `name` | Existing text search dictionary (optionally schema-qualified) |
| `CASCADE` | Automatically drop objects that depend on the dictionary (e.g. configurations using it) |
| `RESTRICT` | Refuse to drop if any objects depend on it (default) |

### Key Constraints
- Must be the **owner** of the dictionary.
- Fails if any text search configuration uses the dictionary; add `CASCADE` to drop those configurations too.
- `RESTRICT` is the default.

### Examples
```sql
DROP TEXT SEARCH DICTIONARY english;

-- Force-drop, cascading to dependent configurations
DROP TEXT SEARCH DICTIONARY english CASCADE;
```

---

## CREATE TEXT SEARCH PARSER

**Purpose**: Define a new text search parser (splits text into typed tokens)

### Synopsis
```sql
CREATE TEXT SEARCH PARSER name (
    START = start_function ,
    GETTOKEN = gettoken_function ,
    END = end_function ,
    LEXTYPES = lextypes_function
    [, HEADLINE = headline_function ]
)
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the text search parser to create (can be schema-qualified) |
| `start_function` | Name of the start function for the parser |
| `gettoken_function` | Name of the get-next-token function for the parser |
| `end_function` | Name of the end function for the parser |
| `lextypes_function` | Function returning info about the set of token types the parser produces |
| `headline_function` | Optional function that summarizes a set of tokens (for `ts_headline`) |

### Key Constraints
- A parser defines tokenization (the first stage of the FTS pipeline: document → parser → tokens).
- `START`, `GETTOKEN`, `END`, `LEXTYPES` are **required**; `HEADLINE` is optional.
- Argument types are not given — argument lists for each function type are predetermined.
- Function names can be schema-qualified; arguments can appear in any order.
- Must be a **superuser** to create a parser — an erroneous parser definition could confuse or crash the server.
- A parser is not useful alone; it must be bound into a configuration via `CREATE TEXT SEARCH CONFIGURATION ( PARSER = ... )`.
- Not in the SQL standard.

### Examples
```sql
CREATE TEXT SEARCH PARSER my_parser (
    START = prsd_start,
    GETTOKEN = prsd_nexttoken,
    END = prsd_end,
    LEXTYPES = prsd_lextype,
    HEADLINE = prsd_headline
);
```

---

## ALTER TEXT SEARCH PARSER

**Purpose**: Change the definition of a text search parser (currently only rename / set schema)

### Synopsis
```sql
ALTER TEXT SEARCH PARSER name RENAME TO new_name
ALTER TEXT SEARCH PARSER name SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Existing text search parser (optionally schema-qualified) |
| `new_name` | New name of the parser |
| `new_schema` | New schema for the parser |

### Key Constraints
- Currently the **only supported operations** are `RENAME` and `SET SCHEMA` — you cannot redefine the parser's functions.
- Must be a **superuser** to alter a parser.
- Not in the SQL standard.

### Examples
```sql
ALTER TEXT SEARCH PARSER my_parser RENAME TO my_parser_v2;
ALTER TEXT SEARCH PARSER my_parser SET SCHEMA ftsearch;
```

---

## DROP TEXT SEARCH PARSER

**Purpose**: Remove an existing text search parser

### Synopsis
```sql
DROP TEXT SEARCH PARSER [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the parser does not exist; issue a notice instead |
| `name` | Existing text search parser (optionally schema-qualified) |
| `CASCADE` | Automatically drop objects that depend on the parser (e.g. configurations using it) |
| `RESTRICT` | Refuse to drop if any objects depend on it (default) |

### Key Constraints
- Must be a **superuser** to drop a parser.
- Fails if any text search configuration uses the parser; add `CASCADE` to drop those configurations too.
- `RESTRICT` is the default.

### Examples
```sql
DROP TEXT SEARCH PARSER my_parser;

-- Force-drop, cascading to dependent configurations
DROP TEXT SEARCH PARSER my_parser CASCADE;
```

---

## CREATE TEXT SEARCH TEMPLATE

**Purpose**: Define a new text search template (provides the underlying functions for dictionaries)

### Synopsis
```sql
CREATE TEXT SEARCH TEMPLATE name (
    [ INIT = init_function , ]
    LEXIZE = lexize_function
)
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the text search template to create (can be schema-qualified) |
| `init_function` | Optional name of the init function for the template |
| `lexize_function` | Name of the lexize function for the template (required) — reduces tokens to lexemes |

### Key Constraints
- A template defines the `init`/`lexize` functions that implement dictionaries; a template is **not useful alone** — it must be instantiated as a dictionary via `CREATE TEXT SEARCH DICTIONARY ( TEMPLATE = ... )`.
- `LEXIZE` is **required**; `INIT` is optional.
- Argument types are not given — argument lists are predetermined; function names can be schema-qualified; arguments can appear in any order.
- Must be a **superuser** to create a template — an erroneous template could confuse or crash the server.
- Templates encapsulate the "unsafe" aspects; dictionary parameters are safe for unprivileged users, so creating a dictionary (from an existing template) is not privileged.
- Not in the SQL standard.

### Examples
```sql
CREATE TEXT SEARCH TEMPLATE thesaurus_template (
    INIT = dstheaurus_init,
    LEXIZE = dstheaurus_lexize
);
```

---

## ALTER TEXT SEARCH TEMPLATE

**Purpose**: Change the definition of a text search template (currently only rename / set schema)

### Synopsis
```sql
ALTER TEXT SEARCH TEMPLATE name RENAME TO new_name
ALTER TEXT SEARCH TEMPLATE name SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Existing text search template (optionally schema-qualified) |
| `new_name` | New name of the template |
| `new_schema` | New schema for the template |

### Key Constraints
- Currently the **only supported operations** are `RENAME` and `SET SCHEMA` — you cannot redefine the template's functions.
- Must be a **superuser** to alter a template.
- Not in the SQL standard.

### Examples
```sql
ALTER TEXT SEARCH TEMPLATE thesaurus RENAME TO thesaurus_v2;
ALTER TEXT SEARCH TEMPLATE thesaurus SET SCHEMA ftsearch;
```

---

## DROP TEXT SEARCH TEMPLATE

**Purpose**: Remove an existing text search template

### Synopsis
```sql
DROP TEXT SEARCH TEMPLATE [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the template does not exist; issue a notice instead |
| `name` | Existing text search template (optionally schema-qualified) |
| `CASCADE` | Automatically drop objects that depend on the template (e.g. dictionaries using it) |
| `RESTRICT` | Refuse to drop if any objects depend on it (default) |

### Key Constraints
- Must be a **superuser** to drop a template.
- Fails if any text search dictionary uses the template; add `CASCADE` to drop those dictionaries too.
- `RESTRICT` is the default.

### Examples
```sql
DROP TEXT SEARCH TEMPLATE thesaurus;

-- Force-drop, cascading to dependent dictionaries
DROP TEXT SEARCH TEMPLATE thesaurus CASCADE;
```

---

## Appendix: Object Hierarchy & Privileges

| Object | Built From | Privilege to CREATE | Privilege to ALTER/DROP |
|--------|-----------|--------------------|------------------------|
| CONFIGURATION | parser + dictionary mappings | owner (non-privileged) | owner |
| DICTIONARY | template + options | owner (non-privileged) | owner |
| PARSER | C functions (START/GETTOKEN/END/LEXTYPES) | superuser | superuser |
| TEMPLATE | C functions (INIT/LEXIZE) | superuser | superuser |

**FTS pipeline** (document → `tsvector`): parser tokenizes → dictionaries lexize → `tsvector` stores lexemes+positions+weights; queries use `tsquery` + `@@`. Default configuration = `default_text_search_config`.

**Indexes**: GIN (preferred, supports `@@` natively) on `tsvector` columns; GiST uses a lossy `tsvector` signature and requires recheck (GiST recheck classed as equivalent in `testing/.../sqlstate-expectation.md`).

**PG18 collation change**: FS now uses the cluster's default collation provider instead of a fixed libc; after a major-version upgrade, `REINDEX` any `tsvector` indexes that may depend on collation-sensitive lexeme ordering.
