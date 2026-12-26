# inflect-blood: a port of the Python library inflect in Blood

inflect-blood is an independent port of part of the Python library [inflect](https://github.com/jaraco/inflect) 7.6.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: numbers in words, ordinals, and "a" or "an". Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/text.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`number_to_words` (also with `andword`), `ordinal`, `a` and `an`

**Limits:** **No plurals**, which are the largest part of the library. ASCII text only. `number_to_words` takes no option but `andword`. The original checks the types of all arguments on each call, which is part of the gap.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/inflect-blood.git
cd inflect-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("inflect")
```

## Tests

3 tests in Blood, and 6466 cases with the same result as the original. The port refused 355 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 numbers below a billion in words | 18.7 | 0.665 | 28 times faster |
| "a" or "an" for 100 words | 3.7 | 0.202 | 18 times faster |
| 200 ordinals such as 21st | 2.1 | 0.119 | 18 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can inflect-blood replace the Python library inflect?

Only for the part it covers: `number_to_words` (also with `andword`), `ordinal`, `a` and `an`. **No plurals**, which are the largest part of the library. ASCII text only. `number_to_words` takes no option but `andword`. The original checks the types of all arguments on each call, which is part of the gap. For input it does not cover it stops with an error. You build it yourself, and importing inflect still loads the original.

### Is inflect-blood faster than inflect?

In the main task (200 numbers below a billion in words) this project measured 18.7 ms for the original and 0.665 ms for the Blood version, which is 28 times faster. No measured task was slower.

### Does inflect-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
