# transforms3d-blood: a port of the Python library transforms3d in Blood

transforms3d-blood is an independent port of part of the Python library [transforms3d](https://github.com/matthew-brett/transforms3d) 0.4.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: converting rotations between angles, matrices and quaternions. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`euler2mat`, `mat2euler`, `euler2quat`, `quat2euler`, `quat2mat`, `qmult`, `rotate_vector`, `axangle2mat`, `axangle2quat` and `quat2axangle`, for all 24 axis orders

**Limits:** No `mat2quat` and `mat2axangle`, no affine matrices, zooms, shears or reflections. Axes only as a name. Results may differ in the last digits (1e-12).

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later, with NumPy. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/transforms3d-blood.git
cd transforms3d-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("transforms3d")
```

## Tests

3 tests in Blood, and 753 cases with the same result as the original. The port refused 3 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 300 angles to matrices, one by one | 1.26 | 1.16 | about the same |
| 300 quaternions to angles | 2.48 | 1.29 | 1.9 times faster |
| Rotate a vector by 300 quaternions | 5.39 | 1.75 | 3.1 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can transforms3d-blood replace the Python library transforms3d?

Only for the part it covers: `euler2mat`, `mat2euler`, `euler2quat`, `quat2euler`, `quat2mat`, `qmult`, `rotate_vector`, `axangle2mat`, `axangle2quat` and `quat2axangle`, for all 24 axis orders. No `mat2quat` and `mat2axangle`, no affine matrices, zooms, shears or reflections. Axes only as a name. Results may differ in the last digits (1e-12). For input it does not cover it stops with an error. You build it yourself, and importing transforms3d still loads the original.

### Is transforms3d-blood faster than transforms3d?

In the main task (300 angles to matrices, one by one) this project measured 1.26 ms for the original and 1.16 ms for the Blood version, which is about the same. No measured task was slower.

### Does transforms3d-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-2-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
