## KaMRaT index

KaMRaT index module only takes a feature count matrix and generates the index from it as output.

### Input file

KaMRaT index module takes directly the k-mer count matrix as input. The matrix should by `(P + 1) rows` x `(N + 1) columns`, where:
- P is the feature number;
- N is the sample number;
- the first row and the first column is the matrix header and feature strings (k-mers or general feature names), respectively.

### Output files

KaMRaT index module outputs 3 files as results, in the folder indicated by `-outdir` argument:
- idx-meta.bin
- idx-mat.bin
- idx-pos.bin

The "idx-meta.bin" file contains metadata of the analysis, including:
- Line 1: sample number, k-mer length (0 if in general feature mode), and strandedness (only if k-mer length is not 0, "T" if stranded RNA-seq data, "F" if not). The items are separated by a `\t` character;
- Line 2: the header line of k-mer count table.

The "idx-mat.bin" file indexes the count matrix in binary form: for each feature (whether k-mers or general ones), firstly output its binarized count vector (`smp_num` float elements), then the feature string (k-mer sequence or general feature name). This is followed by a new line character.

The "idx-pos.bin" file records the feature count vectors' index position, depending on the indexing mode:
- For k-mer features, pairs of binarized `(k-mer code, index position)` (uint64_t and size_t) are continuously written feature by feature;
- For general features, only binarized `index position` (size_t) is continuously written feature by feature.

## KaMRaT filter/mask

The operational modules filter and mask only take results of KaMRaT index, and can generate two different types of output.

### Input files

A directory indicated by `-idxdir` argument, containing 3 files as described above:
- idx-meta.bin
- idx-mat.bin
- idx-pos.bin

### Output files

If the modules are used for obtaining final results (`-withcounts`), the result is a feature count matrix of `(p + 1) rows` x `(N + 1) columns`, where:
- p is the reduced feature number, p < P;
- N is the sample number;
- the first row and the first column is the matrix header and feature strings (k-mers or general feature names), respectively.

If the modules are used for generating intermediate results for KaMRaT merge/rank (by default), the result is a binarized multi-row file. Each row has 4 items, separated by the `\t` character:
- k-mer sequence or general feature name
- a place holder as `0`
- a place holder as `1`
- binarized position in the `idx-mat.bin` file (size_t)

## KaMRaT query

The operational module query only takes results of KaMRaT index, and generates a k-mer/contig count matrix of `(M + 1) rows` x `(N + 1) columns`, where:
- M is the k-mer/contig number in query;
- N is the sample number;
- the first row and the first column is the matrix header and feature strings (k-mers or general feature names), respectively.

## KaMRaT merge/rank

The operational modules merge and rank can takes two types of input and can generates two types of output.

### Input files

If used as a secondary module following filter/mask/merge/rank operations, the intermediate result of the primary module should be offered (`-with` argument) apart from the results of KaMRaT index. This is a multi-row binary file, with each row containing:
- k-mer sequence or general feature name
- feature's score value or representitive level value
- number of merged k-mers
- binarized position in the `idx-mat.bin` file (size_t)

If used directly following the KaMRaT index module (by default), the only input is the results of KaMRaT index.

### Output files

If used as a secondary module following filter/mask/merge/rank operations (`-with` argument), the output should be a feature count matrix of `(p + 1) rows` x `(N + 1) columns` (`-withcounts`), where:
- p is the reduced feature number, p < P;
- N is the sample number;
- the first row and the first column is the matrix header and feature strings (k-mers or general feature names), respectively.

If used directly following the KaMRaT index module (without `-with`), the output can be either of two types:
- a binary multi-row file, with each row containing (without `-withcounts`):
  - k-mer sequence or general feature name
  - feature's score value or representitive level value
  - number of merged k-mers
  - binarized position in the `idx-mat.bin` file (size_t)
- a feature count matrix of `(p + 1) rows` x `(N + 1) columns` (`-withcounts`), where:
  - p is the reduced feature number, p < P;
  - N is the sample number;
  - the first row and the first column is the matrix header and feature strings (k-mers or general feature names), respectively.
