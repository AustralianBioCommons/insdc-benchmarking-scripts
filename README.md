# INSDC Benchmarking Scripts

Benchmark INSDC data transfers from ENA, SRA, and DDBJ using deterministic
datasets and checksum validation.

## Usage

- `benchmark-http`: HTTP/HTTPS transfers using wget.
- `benchmark-ftp`: FTP transfers using Python's ftplib.

### Portability

The toolkit uses Python with third-party libraries and external commands,
so it is not fully platform agnostic.

- Python: requires Python >=3.9,<4.0 and the dependencies declared in
  `pyproject.toml`.
- HTTP benchmarks: require `wget` and either `md5` or `md5sum` on `PATH`.
- FTP transfers: use Python's built-in `ftplib`; the surrounding benchmark
  still requires the project's Python dependencies.
- Network baselines: use Unix-style `ping` and `traceroute` commands.
  Unavailable or incompatible commands produce missing measurements.
- Batch runner: invokes benchmarks through `poetry run`, requiring Poetry.
- Dataset helper scripts: also require `pandas`, which is currently absent
  from the declared dependency lists.

Linux and macOS require the relevant external commands to be installed.
Native Windows use needs adjustments for Unix-style network commands and
compatible HTTP download and checksum tools.

### HTTP

```bash
poetry run benchmark-http \
  --dataset ERR3853594 \
  --repository ENA \
  --deterministic-dataset-file scripts/data/deterministic_datasets_v2.csv \
  --no-submit
```

### FTP

```bash
poetry run benchmark-ftp \
  --dataset ERR3853594 \
  --repository ENA \
  --deterministic-dataset-file scripts/data/deterministic_datasets_v2.csv \
  --no-submit
```

## Dataset and validation

The dataset at `scripts/data/deterministic_datasets_v2.csv` supplies file
URLs and expected MD5 checksums.

Each benchmark downloads the first file for a run and compares its MD5
checksum with the expected value. A failed download or checksum mismatch
marks the result as failed. Multi-file benchmarking is not implemented.

## Results

Results follow the [INSDC benchmarking schema](https://github.com/AustralianBioCommons/insdc-benchmarking-schema).

Protocol values are `wget` for HTTP/HTTPS and `ftp` for FTP.

## Batch runner

`benchmark-runner` runs multiple datasets, filters by category or status,
and aggregates results into CSV. Its CLI differs from the individual
benchmark commands.

## License

Apache 2.0
