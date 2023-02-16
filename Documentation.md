# Using anotherkrunkerclient to its fullest potential

anotherkrunkerclient features a suite of customization features that allow you to get the most out of krunker. Specifications and usage are detailed below.

---

# Privacy

anotherkrunkerclient prides itself on its stock privacy features that distinguishes it from many other modern clients.

## Filter Lists

Web extensions such as [uBlock Origin](https://ublockorigin.com/) help protect your privacy by utilizing "Filter lists" that edit out malicious content such as ads and trackers from most sites. By using the `@cliqz-adblocker-electron` dependency, anotherkrunkerclient can achieve a similar result.

By default, the heaviest filter lists are applied (easylist, ublock-origin, peter-lowe) to ensure maximal efficiency. The neat thing is that, you can further add to the predefined lists in the settings. By inputting a JSON Array (`string[]`) more filters can be applied.

Permitted:

- [x] URLs using http/https protocol
- [x] Text files in the resource swapper, when prefixed with `swapper://`
- [ ] Files outside the resource swapper directory
- [ ] Other internet protocols
- [ ] Plaintext filters

Examples of **incorrect** usage:

```json
[
    "ftp://user@host/foo/bar.txt",
    5,
    "krunker.io###termsInfo",
    "/home/philip-fry/filters.txt"
]
```

Examples of **correct** usage:

```json
[
    "https://pastebin.com/raw/b9Ap0hBC",
    "swapper://filters.txt"
]
```

## User-Agent Spoof

.