
**-- Page in Development --**
#

## Installation and environments
Most of the toolchain can live comfortably in a single environment, which keeps installation straightforward. SeqSero2, and sometimes Kleborate, benefit from being isolated into dedicated environments because of their Python/Biopython requirements. The recommended approach uses mamba to create a base environment for the main workflow and small auxiliary environments for the few picky tools. The pipeline automatically runs those tools inside the designated environments when the environment variables, for example BACTIPIPE_ENV_SEQSERO2 are set. If those variables are not present, the current environment is used.