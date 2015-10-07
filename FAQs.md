# Frequently Asked Questions

## Why yet another file format?

This is not a new file format. It is already being used in many applications (such as Docker, Fluentd, and PyWB) and proved to be useful, efficient, and expressive. However, it has not been formally defined, hence it is lacking a media type for general usage on the Web. Some tools are wrongly calling it JSON.

## How is it different from NDJSON or JSON-L?

Newline Delimited JSON (NDJSON) and JSON Log Format (JSON-L) are essentially subsets of our proposed format Object Resource Stream (ORS) as they only allow a valid JSON block in each line while ORS provisions an optional prefix string to serve as a key for each JSON block which helps in lexicographical ordering and allows use of many text processing tools.

From another perspective NDJSON, JSON-L and ORS all are trying to achieve one simple goal; allow streaming style consumption of a large JSON file that would otherwise only be meaningful when the entire file is loaded (or processed). Which essentially translates to breaking the outer shell of a large JSON file and consuming immediate children individually as stream elements.

Now, looking closely, JSON has two outer constructs:

* List/array style `[obj1, obj2, obj3]` and
* Dict/Object style `{k1: obj1, k2: obj2, k3: obj3}`

If the outer shell of the list form `[]` is broken, and each object is arranged in new lines it will yield NDJSON, but how about the dict form `{}` JSON? That's where ORS jumps in, which allows both the formats. It even allows serialization of a nested JSON to more than one levels by having multiple key prefixes.