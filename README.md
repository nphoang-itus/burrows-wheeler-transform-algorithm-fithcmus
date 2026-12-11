# Burrows–Wheeler Transform

A C++ command-line implementation of the Burrows–Wheeler transform and its inverse. The project also includes backward pattern search and file compression and decompression modes.

![Verified encoding and decoding of banana](docs/images/demo.png)

[Algorithm report (PDF)](Report.pdf) · [Assignment brief (PDF)](Challenge-BWT.pdf) · [License](LICENSE)

## Tech Stack

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white">
</p>

## Build and try a round trip

From the repository root:

~~~sh
c++ -std=c++17 src/main.cpp src/algorithm/*.cpp -o /tmp/bwt
demo_dir=$(mktemp -d)
cd "$demo_dir"
printf banana > sample.txt
/tmp/bwt -c sample.txt encoded.txt --bwt
/tmp/bwt -c encoded.txt decoded.txt
cat encoded.txt decoded.txt
~~~

The encoded sample is `annb$aa`. Decoding recovers `banana`. The transform uses `$` as the end marker.

~~~mermaid
flowchart LR
    A["Source text"] --> B["Burrows–Wheeler transform"]
    B --> C["Transformed text with end marker"]
    C --> D["Inverse transform"]
    D --> E["Original text"]
~~~

## Other commands

| Mode | Arguments |
| --- | --- |
| Pattern search | `-p paragraph.txt patterns.txt matches.txt` |
| Compress | `-cprs input.txt output.bin` |
| Decompress | `-decprs input.bin restored.txt` |

[Transform](src/algorithm/BWT.cpp) · [Pattern search](src/algorithm/PatternSearch.cpp) · [Compression](src/algorithm/Compression.cpp)
