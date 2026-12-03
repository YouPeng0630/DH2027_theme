# DH2027 Theme Analysis

Code and tables for our DH2027 study comparing human annotations with theme labels from poetry websites.

- `1_make_dataset.py` combines human annotations, website themes, and poet-group metadata.
- `2_generate_table.py` calculates theme percentages, rankings, and differences from the General group.
- `results/` contains the four summary tables for human and website themes.

The scripts use Python and pandas. The original annotations and metadata are kept separately; input filenames and paths are specified in the scripts.
