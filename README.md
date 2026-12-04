> **This functionality is now native to o2i loom exports. This repository is no longer needed or maintained.**

# arbtok.cpp

A C++17 port of [arbtok](https://github.com/TigreGotico/arbtok), rule-based Arabic text-to-IPA with tashkeel diacritization. For each function it ports, the port gives the same bytes as the Python package. `PARITY.md` names the reference versions, lists the whole public surface with the status of each name, and records the gaps.

The port holds the rule modules (constants, orthography, nisba, waqf, arabizi, unicode_symbol2label, stress, sandhi, lattice, tokenizer, dialects, version), the text normalization of textnorm and util, and the diacritizers: the rawi ensemble on onnxruntime, `tashkeel`, the lattice-guarded `diacritize` with `arbtok::vocalize`, `fusion`, and the stem, dialect and donor lexicons. textnorm and util speak and read numbers, dates and times in Arabic only. Where the Python package speaks such a form with the module of another language, the call raises `arbtok::NotPortedError`. Where the reference libraries reject a language, the call gives the Python result.

The port also holds the loanword reader `translit`, the G2P class `arbtok::plugin::ArbtokG2PPlugin` that the phoonnx arbtok phonemizer calls, and the three orthography2ipa plugins of `o2i_plugins`. `arbtok::o2i_plugins::register_plugins()` registers them with orthography2ipa.cpp under the name `arbtok`, as the Python entry points do. `arbtok::o2i_plugins::pipeline()` gives the same steps as one orthography2ipa `Pipeline`. `espeak_wrapper` is not ported, because no phoonnx voice path calls it.

## Build

The build needs CMake 3.16 or later, a C++17 compiler, zlib, ICU and the Boost headers. orthography2ipa.cpp is a submodule, so clone with `--recurse-submodules` or run `git submodule update --init --recursive`.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build -j 4 --output-on-failure
```

When the Boost headers are not in a system path, add `-DBoost_INCLUDE_DIR=<dir>` to the first command.

The first configure downloads the onnxruntime 1.31.1 release for Linux x64 and checks its SHA-256. `cmake --install` installs that library beside `libarbtok`.

The lexicon, diacritize and fusion tests read the default stem lexicon from the Hugging Face cache, and ctest runs them with `HF_HUB_OFFLINE=1`. Before the first test run, fetch the lexicon once as `.github/workflows/ci.yml` does, or run any program that loads it while the network is available.

`cmake --install build` installs the library, the headers, the data files under `share/arbtok`, and the CMake package. A project then uses it with `find_package(arbtok)` and links `arbtok::arbtok`. `tests/package_consumer` is such a project. The program reads the data of the install that `find_package` found, also when `cmake --install --prefix` put that install in another prefix and the program is outside it.

## Use

```cpp
#include <arbtok/arbtok.hpp>

arbtok::tokenizer::Sentence sentence("كَتَبَ الْوَلَدُ", "ar");
sentence.ipa();                     // "ˈkataba lˈwaladu"
arbtok::spec_for_lang("ar-EG");     // "arz-EG"
```

```cpp
const auto text = arbtok::vocalize("ذهب الولد إلى المدرسة", "ar");
text.text;                          // "ذَهَب الْوَلَد إِلَى الْمُدَرَّسَة"
text.words[0].provenance;           // "stem-lexicon"
```

```cpp
arbtok::plugin::ArbtokG2PPlugin g2p({"ar-EG"});
g2p.lang;                           // "arz-EG"
g2p.transcribe("السلام عليكم");    // "assaˈlaːm ʕaˈleːkum"

orthography2ipa::G2P o2i("ar", {}, "", false, true, true, true, nullptr, nullptr,
                         arbtok::o2i_plugins::pipeline("ar"));
o2i.transcribe("السلام عليكم");    // "assaˈlaːm ʕaˈlajkum"
o2i.transcribe("كتب");             // "ˈkatab"
```

The named plugins give the same steps. orthography2ipa documents the `plugin_overrides` argument of `G2P` as deprecated, as Python does for `plugins=`:

```cpp
arbtok::o2i_plugins::register_plugins();
orthography2ipa::G2P o2i("ar", {{"normalize", {"arbtok"}}, {"sandhi", {"arbtok"}}});
o2i.transcribe("السلام عليكم");    // "assaˈlaːm ʕaˈlajkum"
```

The default stem lexicon is the Hugging Face dataset `TigreGotico/arabic-stem-lexicon`. It is not bundled, because it is derived from a GPL-2.0 corpus. The first use reads it from the Hugging Face cache, or fetches it with `curl` into that cache. With `HF_HUB_OFFLINE` set, a missing file is an error. `arbtok::diacritize::Options::lexicon` names another source (a path, an `http(s)://` URL or an `hf://` id), or none.

A function raises the C++ class that stands for the Python exception: `arbtok::ValueError`, `arbtok::KeyError` and so on. Each is an `arbtok::Error`, and `python_type()` gives the Python class name. A Python warning goes to the handler that `arbtok::set_warning_handler` installs.

## Tests

`tests/goldens/<module>.jsonl.gz` holds the output of the reference package for each ported module. `arbtok_parity` recomputes every record in C++ and compares the bytes. ctest runs one test per module and splits dialects and diacritize into eight shards each. The `phoonnx` suite is the end-to-end check: it runs the calls that a phoonnx arbtok voice makes into `ArbtokG2PPlugin` and compares the phonemes and the token ids. The `pyre` suite checks the regex engine of the port against Python `re` on the patterns of textnorm and util. The `exceptions` test checks that a call into the number layer raises the arbtok class of the Python exception. Every golden record must give the bytes of Python: the suite has no list of known differences.

The goldens of the model hold the onnxruntime output of one CPU class, which their header names (see `PARITY.md`). On a CPU of another class, these tests fail with a message that names both classes. To test on such a CPU, dump the model goldens on it first:

```sh
tools/dump_model_goldens.sh build/goldens
cmake -S . -B build -DARBTOK_GOLDENS_DIR=$PWD/build/goldens
cmake --build build -j4 && ctest --test-dir build
```

To dump the goldens again, install the reference versions that `PARITY.md` names into a venv, then run the dumper with that interpreter:

```sh
HF_HUB_OFFLINE=1 python -I tools/dump_goldens.py --out-dir tests/goldens \
    --sdist-tests <arbtok-0.0.2a74 sdist>/tests --gold-dir <arbtok repository at the gold commit>/data \
    --corpus <arbtok repository at the gold commit>/tests/ar_test.txt
```

The dumper runs the corpora a second time with an empty stem lexicon, and writes each record that depends on the stem lexicon as the SHA-256 of its line (see `PARITY.md`). The dumper stops when an installed reference package has another version than `PARITY.md` names. It prints the input count and the record count of each corpus. It counts the records again in each file it writes, and stops when the counts differ. `tools/inventory.py` writes the surface table of `PARITY.md` and fails when a name marked as ported is missing from its header.

The three numbers goldens come from their own dumpers under `tools/goldens`, and `src/numbers/PARITY.md` gives their commands.

The textnorm and util dumpers also replay the calls that the sdist tests make, which `tests/data/textnorm_calls.jsonl.gz` holds. `tools/goldens/record_calls.py` records them again. It needs pytest, pandas and pyarrow in the same venv and network access to the Hugging Face Hub, and its docstring gives the command.
