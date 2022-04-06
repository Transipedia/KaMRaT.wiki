## Organization in src/ directory

```text
src/
├── Makefile                  # compile Makefile
├── Makefile.Template         # a template to generate Makefile
├── data_struct
│   ├── contig_elem.cpp       # ContigElem object implementation, used in merge module
│   ├── contig_elem.hpp       # ContigElem object declaration, used in merge module
│   ├── feature_elem.cpp      # FeatureElem object implementation, used in rank module
│   ├── feature_elem.hpp      # FeatureElem object declaration, used in rank module
│   ├── merge_knot.cpp        # MergeKnot object implementation, used in merge module
│   ├── merge_knot.hpp        # MergeKnot object declaration, used in merge module
│   ├── scorer.cpp            # Scorer object implementation, used in rank module
│   └── scorer.hpp            # Scorer object declaration, used in rank module
├── kamrat.cpp                # main function of KaMRaT    <=    ENTRY OF WHOLE KaMRaT
├── kamratFilter.cpp          # FilterMain function        <=        |- Entry of filter module
├── kamratIndex.cpp           # IndexMain function         <=        |- Entry of index module
├── kamratMask.cpp            # MaskMain function          <=        |- Entry of mask module
├── kamratMerge.cpp           # MergeMain function         <=        |- Entry of merge module
├── kamratQuery.cpp           # QueryMain function         <=        |- Entry of query module
├── kamratRank.cpp            # RankMain function          <=        |- Entry of rank module
├── runinfo_files
│   ├── filter_runinfo.hpp    # filter helper and argument parsing functions
│   ├── index_runinfo.hpp     # index helper and argument parsing functions
│   ├── mask_runinfo.hpp      # mask helper and argument parsing functions
│   ├── merge_runinfo.hpp     # merge helper and argument parsing functions
│   ├── query_runinfo.hpp     # query helper and argument parsing functions
│   └── rank_runinfo.hpp      # rank helper and argument parsing functions
└── utils
    ├── index_loading.cpp     # functions for load/write indexes and count parsing
    ├── seq_coding.cpp        # functions for dealing with k-mer uint_64 code
    └── vect_opera.cpp        # functions for dealing with vector operations (Pearson, Spearman, and MAC distances)
```