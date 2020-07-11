
### tpcds-kit
The official TPC-DS tools can be found at [TPCD.ORG](http://www.tpc.org/tpc_documents_current_versions/current_specifications.asp).

This version is based on v2.10.0 and has been modified to:

## Setup
### Linux
Make sure the required development tools are installed:

### MACOS
brew install gcc make flex bison byacc
## Ubuntu:

**sudo apt-get install gcc make flex bison byacc git**
## CentOS/RHEL:

**sudo yum install gcc make flex bison byacc git**
Then run the following commands to clone the repo and build the tools:

git clone 
cd tpcds-kit/tools
make OS=LINUX
macOS
Make sure the required development tools are installed:

xcode-select --install
Then run the following commands to clone the repo and build the tools:

## git clone https://github.com/gregrahn/tpcds-kit.git

### # Compile the toolkit

### # cd tpcds-kit/tools
### # make clean
### # make OS=MACOS
### # (platform can be 'macos' or 'linux').


### # Using the TPC-DS tools
### ## Generate the data.

Data generation is done via dsdgen. See dsdgen -help for all options. If you do not run dsdgen from the tools/ directory then you will need to use the option -DISTRIBUTIONS /.../tpcds-kit/tools/tpcds.idx. The output directory (specified via the -DIR option) must exist prior to running dsdgen.

cd <tpc-ds-toolkit-version>/src/toolkit/tools
**./dsdgen -dir <data_gen_dir> -scale <scale_factor>  -verbose y -terminate n **
**# data_gen_dir => The output directory where data will be generated at.**
**# scale_factor => The scale factor of data.**


# Generate the queries.

The dsqgen utility in the tpcds toolkit may be used to generate the queries. Appropiate options should be passed to this utility. A typical example of its usage is:

cd <tpc-ds-toolkit-version>/tools
./dsqgen -VERBOSE Y -DIALECT <dialectname> -DIRECTORY <query-template-dir> -SCALE <scale-factor> -OUTPUT_DIR <ou