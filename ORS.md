# Introduction

Object Resource Stream (ORS) is a data serialization format for stream of JSON-like objects. It allows flattening a large JSON file so that individual child objects can be consumed independently without that need of loading the entire JSON file. Additionally, it brings the capability of lexicographical ordering and makes the stream of data friendly for text processing tools.

# Lexical Grammar

![ORS](http://4.bp.blogspot.com/-7NUHdUWRC6E/VenV6AlqGnI/AAAAAAAAe0I/JtslxAIHrkQ/s1600/ors-railroad.png)

The above railroad diagram illustrates the grammar of the ORS format. Every entry in this format acquires one line. Empty lines are allowed that should be skipped during the consumption of the file. Apart from the empty lines, every line starts with a string key, followed by a single-line JSON block as the value. The keys are allowed to have optional leading or trailing spaces (SPACE or TAB characters) for indentation, readability, or alignment purposes, but should be skipped when consuming the file. Keys can be empty strings which means values (JSON blocks) can be present without being associated with any keys. Quoting keys is not mandatory, but if necessary one can use double quotes for the purpose. Quoted string keys will preserve any leading or trailing spaces inside quotes. None of the keys or values are allowed to break the line (new lines should be encoded if any) as the line break starts a new entry. As mentioned before, it is allowed to have a value block without a corresponding key, but not the opposite. Since the opening square and curly brackets indicate the start of the JSON block, hence it is necessary to escape them (as well as the escape and double quote characters) if they appear in the keys, and optionally their closing pairs should also be escaped. An ORS parser should skip malformed lines and continue with the remaining document. Optionally the malformed entries can be reported as warnings.

# Media Type and File Extension

We propose `application/ors` as the media type and `.ors` as the file extension for the format.