CVA6_ROOT=../..
export CVA6_REPO_DIR=${CVA6_ROOT}
export HPDCACHE_DIR=${CVA6_ROOT}/core/cache_subsystem/hpdcache
export TARGET_CFG=${CVA6_ROOT}/verif/formal/formal

.PHONY: filelist
filelist:
	mkdir -p build
	python3 tools/flist.py ../../core/Flist.cva6 --copy build/copy > build/filelist.txt


.PHONY: jg
jg:
	jg -allow_unsupported_OS verify.tcl
