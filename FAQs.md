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

Let's take an example to illustrate what NDJSON or JSON-L are lacking. Consider a Web API that provides country related data in the following format:

```js
[
  {
    "countryCode": "AD",
    "countryName": "Andorra",
    "population": "84000",
    "capital": "Andorra la Vella",
    "continent": "EU",
    "languages": ["ca"]
  },
  {
    "countryCode": "AE",
    "countryName": "United Arab Emirates",
    "population": "4975593",
    "capital": "Abu Dhabi",
    "continent": "AS",
    "languages": ["ar-AE", "fa", "en", "hi", "ur"]
  },
  {
    "countryCode": "AF",
    "countryName": "Afghanistan",
    "population": "29121286",
    "capital": "Kabul",
    "continent": "AS",
    "languages": ["fa-AF", "ps", "uz-AF", "tk"]
  }
]
```

This can be converted to NDJSON, JSON-L, or ORS as following:

```js
{"countryCode": "AD", "countryName": "Andorra", "population": "84000", "capital": "Andorra la Vella", "continent": "EU", "languages": ["ca"]}
{"countryCode": "AE", "countryName": "United Arab Emirates", "population": "4975593", "capital": "Abu Dhabi", "continent": "AS", "languages": ["ar-AE", "fa", "en", "hi", "ur"]}
{"countryCode": "AF", "countryName": "Afghanistan", "population": "29121286", "capital": "Kabul", "continent": "AS", "languages": ["fa-AF", "ps", "uz-AF", "tk"]}
```

Now consider if the original API had the data in a slightly different format where the country codes were used as keys for each block and the overall response was an object not a list like this:

```js
{
  "AD": {
    "countryName": "Andorra",
    "population": "84000",
    "capital": "Andorra la Vella",
    "continent": "EU",
    "languages": ["ca"]
  },
  "AE": {
    "countryName": "United Arab Emirates",
    "population": "4975593",
    "capital": "Abu Dhabi",
    "continent": "AS",
    "languages": ["ar-AE", "fa", "en", "hi", "ur"]
  },
  "AF": {
    "countryName": "Afghanistan",
    "population": "29121286",
    "capital": "Kabul",
    "continent": "AS",
    "languages": ["fa-AF", "ps", "uz-AF", "tk"]
  }
}
```

In this case, NDJSON and JSON-L will fail to flatten it (without extra wrapper of some sort). However, ORS will allow transformation of the data as following:

```js
AD {"countryName": "Andorra", "population": "84000", "capital": "Andorra la Vella", "continent": "EU", "languages": ["ca"]}
AE {"countryName": "United Arab Emirates", "population": "4975593", "capital": "Abu Dhabi", "continent": "AS", "languages": ["ar-AE", "fa", "en", "hi", "ur"]}
AF {"countryName": "Afghanistan", "population": "29121286", "capital": "Kabul", "continent": "AS", "languages": ["fa-AF", "ps", "uz-AF", "tk"]}
```

Let's a step further and assume if the API gave the data in a nested style where entire response object is divided into continents and every continent object has countries as child objects as follows:

```js
{
  "EU": {
    "AD": {
      "countryName": "Andorra",
      "population": "84000",
      "capital": "Andorra la Vella",
      "languages": ["ca"]
    }
  },
  "AS": {
    "AE": {
      "countryName": "United Arab Emirates",
      "population": "4975593",
      "capital": "Abu Dhabi",
      "languages": ["ar-AE", "fa", "en", "hi", "ur"]
    },
    "AF": {
      "countryName": "Afghanistan",
      "population": "29121286",
      "capital": "Kabul",
      "languages": ["fa-AF", "ps", "uz-AF", "tk"]
    }
  }
}
```

In ORS, this can be transformed as following:

```js
EU AD {"countryName": "Andorra", "population": "84000", "capital": "Andorra la Vella", "languages": ["ca"]}
AS AE {"countryName": "United Arab Emirates", "population": "4975593", "capital": "Abu Dhabi", "languages": ["ar-AE", "fa", "en", "hi", "ur"]}
AS AF {"countryName": "Afghanistan", "population": "29121286", "capital": "Kabul", "languages": ["fa-AF", "ps", "uz-AF", "tk"]}
```

If this output is sorted, it will produce an output that has primary sorting on Continent codes and secondary sorting on country codes, which will enable text processing very easy and will enable binary lookup on disk. Also, it is possible to retain the key-value pairs inside the object even if those are extracted out as prefixes.