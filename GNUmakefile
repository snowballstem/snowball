# -*- makefile -*-

# After changing this, run `make update_version` to update various sources
# which hard-code it.
SNOWBALL_VERSION = 3.2.1

ifeq ($(OS),Windows_NT)
EXEEXT = .exe
endif

# `make SAVETMP=1` to save stemwords output for UTF-8 C stemmers on failure.
# Intended for use with snowball-data's stemmer-compare.
ifneq '$(SAVETMP)' ''
.NOTPARALLEL:
TEE_TO_TMP_TXT:=tee tmp.txt|
CLEAN_TMP_TXT:=rm -f tmp.txt
endif

# Use to hook up runtime tests (see `setup_runtime_tests` target below).
-include overrides.mk

# `make SNOWBALL_FLAGS=-comments` to generate target language code with
# comments indicating the corresponding lines in the .sbl source.
#
# `make SNOWBALL_FLAGS=-Werror` to turn warnings into errors.
SNOWBALL_FLAGS ?=
SNOWBALL_COMPILE := ./snowball $(SNOWBALL_FLAGS)

# Ada

gprbuild ?= gprbuild
ada_src_main_dir = ada
ada_src_dir = $(ada_src_main_dir)/algorithms

# C

ARFLAGS = -cr
c_src_dir = src_c
ifeq '$(filter %cl,$(CC))' ''
o_for_obj = -o
o_for_exe = -o
ARFLAGS_ = $(ARFLAGS) # Includes a trailing space.
else
o_for_obj = -Fo:
o_for_exe = -Fe:
AR = lib -nologo
# Frustratingly, LIB.EXE's `-out:` option doesn't allow a space to follow
# (unlike CL.EXE's `-Fo:` and `-Fe:` options) so ARFLAGS_ has to be used
# without a space after it.  For more sensible compilers ARFLAGS_ is set
# to include a trailing space.
ARFLAGS_ = -out:
endif

# C++

CXX ?= c++
CXXFLAGS=-g -O2 -W -Wall -Wcast-qual -Wmissing-declarations -Wshadow $(WERROR)
cxx_src_dir = cxx

ifdef SNOWBALL_WIDE
CXXFLAGS += -DSNOWBALL_WIDE
cxx_encoding_opt := -w
else
cxx_encoding_opt := -u
endif

# C#

MONO ?= mono
MCS ?= mcs
csharp_src_main_dir = csharp/Snowball
csharp_src_dir = $(csharp_src_main_dir)/Algorithms
csharp_sample_dir = csharp/Stemwords

# Dart

DART ?= dart
DART_RUN_FLAGS ?= --enable-asserts
dart_src_main_dir = dart/lib
dart_src_dir = $(dart_src_main_dir)/ext
dart_runtime_dir = dart/lib/src
dart_gen_dir = dart/lib/gen
dart_example_dir = dart/example
dart_package_dir = dart

# Go

go ?= go
goflags ?= stemwords/algorithms.go stemwords/main.go
gofmt ?= gofmt
go_src_main_dir = go
go_src_dir = $(go_src_main_dir)/algorithms

# Java

JAVACFLAGS ?=
JAVAC ?= javac
JAVA ?= java -ea
java_src_main_dir = java/org/tartarus/snowball
java_src_dir = $(java_src_main_dir)/ext

# Javascript

js_output_dir = js_out
js_runtime_dir = javascript
js_sample_dir = sample
JSRUN ?= node
JSTYPE ?= global

# Pascal

FPC ?= fpc
# Enable warnings, info, notes; select "FILE:LINE:" diagnostic format.
FPC_FLAGS ?= -veiwnr
pascal_src_dir = pascal

# PHP

php_output_dir = php_out
php_runtime_dir = php
PHP ?= php

# Python

python ?= python3
python_output_dir = python_out
python_runtime_dir = snowballstemmer
python_sample_dir = sample

# Rust

cargo ?= cargo
cargoflags ?= --release
rust_src_main_dir = rust/src
rust_src_dir = $(rust_src_main_dir)/snowball/algorithms

# Zig

zig ?= zig
zig_src_dir = zig

DIFF = diff
ifeq ($(OS),Windows_NT)
DIFF = diff --strip-trailing-cr
endif

# If iconv isn't installed you can use iconv.py instead via:
#
#   make check ICONV='python iconv.py'
ICONV ?= iconv

# Where the data files are located - assumes their repo is checked out as
# a sibling to this one.
STEMMING_DATA ?= ../snowball-data
STEMMING_DATA_ABS := $(abspath $(STEMMING_DATA))

# Keep one in $(THIN_FACTOR) entries from gzipped vocabularies.
THIN_FACTOR ?= 3

ifneq (1,$(THIN_FACTOR))
ifneq (,$(THIN_FACTOR))
# Command to thin out the testdata.  Used for Python tests, which otherwise
# take a long time (unless you use pypy).
THIN_TEST_DATA := |awk '(FNR % $(THIN_FACTOR) == 0){print}'
endif
endif

tarball_ext = .tar.gz

ALGORITHMS ?= algorithms
MODULES ?= libstemmer/modules.txt

# algorithms.mk is generated from the file $(MODULES) and defines:
# * libstemmer_algorithms
# * ISO_8859_1_algorithms
# * ISO_8859_2_algorithms
# * KOI8_R_algorithms
include algorithms.mk

other_algorithms ?= lovins

all_algorithms = $(libstemmer_algorithms) $(other_algorithms)

COMPILER_SOURCES = compiler/analyser.c \
		   compiler/driver.c \
		   compiler/generator.c \
		   compiler/generator_ada.c \
		   compiler/generator_c.c \
		   compiler/generator_csharp.c \
		   compiler/generator_dart.c \
		   compiler/generator_go.c \
		   compiler/generator_java.c \
		   compiler/generator_js.c \
		   compiler/generator_pascal.c \
		   compiler/generator_php.c \
		   compiler/generator_python.c \
		   compiler/generator_rust.c \
		   compiler/generator_zig.c \
		   compiler/space.c \
		   compiler/tokeniser.c

COMPILER_HEADERS = compiler/header.h \
		   compiler/tokens.h

# C

RUNTIME_SOURCES  = runtime/api.c \
		   runtime/snowball_runtime.c

RUNTIME_HEADERS  = runtime/api.h \
		   runtime/snowball_runtime.h

LIBSTEMMER_SOURCES = libstemmer/libstemmer.c
LIBSTEMMER_UTF8_SOURCES = libstemmer/libstemmer_utf8.c
LIBSTEMMER_HEADERS = include/libstemmer.h libstemmer/modules.h libstemmer/modules_utf8.h
LIBSTEMMER_EXTRA = $(MODULES) libstemmer/libstemmer_c.in

STEMWORDS_SOURCES = examples/stemwords.c
STEMTEST_SOURCES = tests/stemtest.c

# C++

CXX_STEMWORDS_SOURCES = $(cxx_src_dir)/stemwords.cxx
CXX_RUNTIME_SOURCES = $(cxx_src_dir)/stemmer.cxx $(cxx_src_dir)/snowball_runtime.cxx
CXX_SOURCES = $(libstemmer_algorithms:%=$(cxx_src_dir)/%_stemmer.cxx)
CXX_HEADERS = $(libstemmer_algorithms:%=$(cxx_src_dir)/%_stemmer.h)

CXX_STEMWORDS_OBJECTS = $(CXX_STEMWORDS_SOURCES:.cxx=.o)
CXX_RUNTIME_OBJECTS = $(patsubst %.c,%.o,$(patsubst %.cxx,%.o,$(CXX_RUNTIME_SOURCES)))
CXX_OBJECTS = $(CXX_SOURCES:.cxx=.o)

# C#

CSHARP_RUNTIME_SOURCES = csharp/Snowball/Among.cs \
			 csharp/Snowball/Stemmer.cs \
			 csharp/Snowball/AssemblyInfo.cs

CSHARP_STEMWORDS_SOURCES = csharp/Stemwords/Program.cs

# Dart

DART_RUNTIME_SOURCES = dart/lib/src/snowball.dart \
		       dart/lib/src/algorithms.dart

DART_PACKAGE_SOURCES = dart/lib/snowball.dart

DART_TEST_SOURCES = dart/example/test_app.dart

DART_PACKAGE_FILES = dart/pubspec.yaml \
		     dart/analysis_options.yaml \
		     dart/.gitignore

# Java

JAVA_RUNTIME_SOURCES = java/org/tartarus/snowball/Among.java \
		       java/org/tartarus/snowball/CharArraySequence.java \
		       java/org/tartarus/snowball/SnowballProgram.java \
		       java/org/tartarus/snowball/SnowballStemmer.java \
		       java/org/tartarus/snowball/TestApp.java

# Javascript

JS_RUNTIME_SOURCES = javascript/base-stemmer.js

JS_SAMPLE_SOURCES = javascript/stemwords.js

# Pascal

PASCAL_RUNTIME_SOURCES = pascal/SnowballProgram.pas

PASCAL_STEMWORDS_SOURCES = pascal/stemwords.dpr

# PHP

PHP_RUNTIME_SOURCES = php/base-stemmer.php

# Python

PYTHON_RUNTIME_SOURCES = python/snowballstemmer/basestemmer.py \
		         python/snowballstemmer/among.py

PYTHON_SAMPLE_SOURCES = python/testapp.py \
		        python/stemwords.py

PYTHON_PACKAGE_FILES = python/MANIFEST.in \
		       python/pyproject.toml \
		       python/setup.py \
		       python/setup.cfg

PYTHON_STEMWORDS_SOURCE = python/stemwords.py

COMMON_FILES = COPYING \
	       NEWS

ALL_ALGORITHM_FILES = $(all_algorithms:%=$(ALGORITHMS)/%.sbl)
C_LIB_SOURCES = $(libstemmer_algorithms:%=$(c_src_dir)/stem_UTF_8_%.c) \
		$(KOI8_R_algorithms:%=$(c_src_dir)/stem_KOI8_R_%.c) \
		$(ISO_8859_1_algorithms:%=$(c_src_dir)/stem_ISO_8859_1_%.c) \
		$(ISO_8859_2_algorithms:%=$(c_src_dir)/stem_ISO_8859_2_%.c)
C_LIB_HEADERS = $(libstemmer_algorithms:%=$(c_src_dir)/stem_UTF_8_%.h) \
		$(KOI8_R_algorithms:%=$(c_src_dir)/stem_KOI8_R_%.h) \
		$(ISO_8859_1_algorithms:%=$(c_src_dir)/stem_ISO_8859_1_%.h) \
		$(ISO_8859_2_algorithms:%=$(c_src_dir)/stem_ISO_8859_2_%.h)
C_OTHER_SOURCES = $(other_algorithms:%=$(c_src_dir)/stem_UTF_8_%.c)
C_OTHER_HEADERS = $(other_algorithms:%=$(c_src_dir)/stem_UTF_8_%.h)
JAVA_SOURCES = $(libstemmer_algorithms:%=$(java_src_dir)/%Stemmer.java)
CSHARP_SOURCES = $(libstemmer_algorithms:%=$(csharp_src_dir)/%Stemmer.generated.cs)
DART_SOURCES = $(libstemmer_algorithms:%=$(dart_src_dir)/%_stemmer.dart) \
	$(dart_runtime_dir)/algorithms.dart
PASCAL_SOURCES = $(ISO_8859_1_algorithms:%=$(pascal_src_dir)/%Stemmer.pas)
PYTHON_SOURCES = $(libstemmer_algorithms:%=$(python_output_dir)/%_stemmer.py) \
		 $(python_output_dir)/__init__.py
JS_SOURCES = $(libstemmer_algorithms:%=$(js_output_dir)/%-stemmer.js) \
	$(js_output_dir)/base-stemmer.js
PHP_SOURCES = $(libstemmer_algorithms:%=$(php_output_dir)/%-stemmer.php) \
	$(php_output_dir)/base-stemmer.php
RUST_SOURCES = $(libstemmer_algorithms:%=$(rust_src_dir)/%_stemmer.rs)
ZIG_SOURCES = $(libstemmer_algorithms:%=$(zig_src_dir)/%_stemmer.zig) \
	$(zig_src_dir)/algorithms.zig
GO_SOURCES = $(libstemmer_algorithms:%=$(go_src_dir)/%_stemmer.go) \
	$(go_src_main_dir)/stemwords/algorithms.go
ADA_SOURCES = $(libstemmer_algorithms:%=$(ada_src_dir)/stemmer-s_%.ads) \
        $(libstemmer_algorithms:%=$(ada_src_dir)/stemmer-s_%.adb) \
        $(ada_src_dir)/stemmer-factory.ads $(ada_src_dir)/stemmer-factory.adb

COMPILER_OBJECTS=$(COMPILER_SOURCES:.c=.o)
RUNTIME_OBJECTS=$(RUNTIME_SOURCES:.c=.o)
LIBSTEMMER_OBJECTS=$(LIBSTEMMER_SOURCES:.c=.o)
LIBSTEMMER_UTF8_OBJECTS=$(LIBSTEMMER_UTF8_SOURCES:.c=.o)
STEMWORDS_OBJECTS=$(STEMWORDS_SOURCES:.c=.o)
STEMTEST_OBJECTS=$(STEMTEST_SOURCES:.c=.o)
C_LIB_OBJECTS = $(C_LIB_SOURCES:.c=.o)
C_OTHER_OBJECTS = $(C_OTHER_SOURCES:.c=.o)
JAVA_CLASSES = $(JAVA_SOURCES:.java=.class)
JAVA_RUNTIME_CLASSES=$(JAVA_RUNTIME_SOURCES:.java=.class)

CFLAGS=-g -O2 -W -Wall -Wcast-qual -Wmissing-prototypes -Wmissing-declarations -Wshadow $(WERROR)
CPPFLAGS=

INCLUDES=-Iinclude

all: snowball$(EXEEXT) libstemmer.a stemwords$(EXEEXT) $(C_OTHER_SOURCES) $(C_OTHER_HEADERS) $(C_OTHER_OBJECTS)

algorithms.mk: GNUmakefile libstemmer/mkalgorithms.pl $(MODULES)
	libstemmer/mkalgorithms.pl algorithms.mk $(MODULES)

clean:
	rm -f $(CLEANFILES)
	rm -rf $(CLEANDIRS)

update_version:
	perl -pi -e '/SNOWBALL_VERSION/ && s/\d+\.\d+\.\d+/$(SNOWBALL_VERSION)/' \
		compiler/header.h \
		csharp/Snowball/AssemblyInfo.cs \
		dart/pubspec.yaml \
		python/setup.py
	perl -pi -e 's/(libstemmer_c-)\d+\.\d+.\d+/$${1}$(SNOWBALL_VERSION)/' README.rst

# Generate and build for all target languages.
everything: ada all cxx csharp dart go java js pascal python rust zig

# Generate code for all languages.  Override build tools to do as little code
# building as possible.
generate: gprbuild=perl -e '$$ARGV[0] eq "-Pgenerate" and unshift @ARGV, "gprbuild" and exec @ARGV' --
generate: CXX=:
generate: MCS=:
generate: DART=:
generate: go=:
generate: JAVAC=:
generate: FPC=:
generate: everything

# The directories where generated code goes for all languages.
ALL_CODE_DIRS := \
	ada src_c cxx csharp dart go java js_out pascal python_out rust zig

# When runtime tests are enabled, this gets overridden by overrides.mk.
BASELINE ?= baseline

baseline-create: generate
	rm -rf *.$(BASELINE)
	for d in $(ALL_CODE_DIRS) ; do cp -a $$d $$d.$(BASELINE) ; done
	rm -rf *.$(BASELINE)/*.o ada.$(BASELINE)/obj pascal.$(BASELINE)/*.ppu *.$(BASELINE)/stemwords$(EXEEXT)
	find java.$(BASELINE) -name '*.class' -delete

baseline-diff:
	@for d in $(ALL_CODE_DIRS) ; do diff -ru -x'*.o' -x'obj' -x'*.ppu' -x'*.class' -x'Cargo.lock' -x'target' $$d.$(BASELINE) $$d ; done

BENCH ?= bench

BENCH_SUFFIX ?= $(shell git describe)

# Run stemwords on the sample vocabulary under valgrind's cachegrind tool,
# which counts simulated CPU cycles.  This won't exactly match a real CPU, but
# different CPUs perform differently, and cachegrind has the significant
# advantage that the answers are repeatable so you don't have to guess whether
# an apparent improvement is just noice.
#
# The main limitation of this profiling is that the sample vocabularies won't
# exercise the stemmers in the same way as indexing real text does because
# words are either in the list or not, whereas word frequency Jin real text
# tends to have a Zipf distribution, with some words being much more common
# (e.g. "the" in English).  There's also a reverse correlation between word
# length and frequency.  So you should not take the reported percentage
# improvements here as being what real world use will actually see.  A real
# indexer will also likely spend more time getting text to index.
#
# By default the results are tagged with `git describe`, but this can be
# overridden by e.g.:
#
# make benchmark BENCH_SUFFIX=base
#
# Results are written to subdirectory `bench` by default, which can be
# overridden with e.g.:
#
# make benchmark BENCH=benchmark-results
benchmark: stemwords$(EXEEXT)
	rm -f $(BENCH)/cachegrind.out.*.$(BENCH_SUFFIX)
	mkdir -p $(BENCH)
	for a in $(libstemmer_algorithms) ; do \
	  if [ -f ../snowball-data/"$$a"/voc.txt.gz ] ; then \
	    gzip -dc ../snowball-data/"$$a"/voc.txt.gz | \
	      valgrind --tool=cachegrind --cache-sim=yes --branch-sim=yes \
	      --cachegrind-out-file="$(BENCH)/cachegrind.out.$$a.$(BENCH_SUFFIX)" \
	      $(RUN_STEMWORDS) -l "$$a" > /dev/null ; \
	  else \
	    valgrind --tool=cachegrind --cache-sim=yes --branch-sim=yes \
	    --cachegrind-out-file="$(BENCH)/cachegrind.out.$$a.$(BENCH_SUFFIX)" \
	    $(RUN_STEMWORDS) -l "$$a" > /dev/null < ../snowball-data/"$$a"/voc.txt ; \
	  fi \
	done

benchmark-diff:
	@for a in $(libstemmer_algorithms) ; do \
	  ./cg_estimate $(if $(BENCH_SUFFIX),$(BENCH)/cachegrind.out.$$a.$(BENCH_SUFFIX)) $(BENCH)/cachegrind.out.$$a.* ;\
	done

.PHONY: all clean update_version everything generate baseline-create baseline-diff benchmark benchmark-diff

$(STEMMING_DATA)/% $(STEMMING_DATA_ABS)/%:
	@[ -f '$@' ] || { echo '$@: Test data not found'; echo 'Checkout the snowball-data repo as "$(STEMMING_DATA_ABS)"'; exit 1; }

snowball$(EXEEXT): $(COMPILER_OBJECTS)
	$(CC) $(CFLAGS) $(LDFLAGS) $(o_for_exe) $@ $^

$(COMPILER_OBJECTS): $(COMPILER_HEADERS)

# List of files/glob patterns to remove on clean.  This gets appended to by
# each target language section.
CLEANFILES := $(COMPILER_OBJECTS) $(RUNTIME_OBJECTS) \
	      $(LIBSTEMMER_OBJECTS) $(LIBSTEMMER_UTF8_OBJECTS) $(STEMWORDS_OBJECTS) snowball$(EXEEXT) \
	      libstemmer.a stemwords$(EXEEXT) \
              libstemmer/modules.h \
              libstemmer/modules_utf8.h \
	      stemtest$(EXEEXT) $(STEMTEST_OBJECTS) \
              libstemmer/mkinc.mak libstemmer/mkinc_utf8.mak \
              libstemmer/libstemmer.c libstemmer/libstemmer_utf8.c \
	      algorithms.mk

# List of directories to recursively remove on clean.  This gets appended to by
# each target language section.
CLEANDIRS := dist

# Ada

ifneq '$(filter grouped-target,$(.FEATURES))' ''
# Grouped-targets were added in GNU make 4.3.
$(ada_src_dir)/stemmer-s_%.adb $(ada_src_dir)/stemmer-s_%.ads &: $(ALGORITHMS)/%.sbl snowball
else
# This will fail to recreate the .ads if it is deleted but the corresponding
# .adb is still present and up-to-date.  That seems better than forcing a
# serial build with .NOTPARALLEL which it seems can only be applied to an
# entire makefile, not per-rule.
$(ada_src_dir)/stemmer-s_%.ads: $(ada_src_dir)/stemmer-s_%.adb
	@:

$(ada_src_dir)/stemmer-s_%.adb: $(ALGORITHMS)/%.sbl snowball
endif
	@mkdir -p $(ada_src_dir)
	$(SNOWBALL_COMPILE) $< -ada -P 'S_$*' -o $@

# C

libstemmer/libstemmer.c: libstemmer/libstemmer_c.in
	sed 's/@MODULES_H@/modules.h/' $^ >$@

libstemmer/libstemmer_utf8.c: libstemmer/libstemmer_c.in
	sed 's/@MODULES_H@/modules_utf8.h/' $^ >$@

libstemmer/modules.h libstemmer/mkinc.mak: libstemmer/mkmodules.pl $(MODULES)
	libstemmer/mkmodules.pl $@ $(c_src_dir) $(MODULES) libstemmer/mkinc.mak

libstemmer/modules_utf8.h libstemmer/mkinc_utf8.mak: libstemmer/mkmodules.pl $(MODULES)
	libstemmer/mkmodules.pl $@ $(c_src_dir) $(MODULES) libstemmer/mkinc_utf8.mak utf8

libstemmer/libstemmer.o: libstemmer/modules.h $(C_LIB_HEADERS)

libstemmer.a: libstemmer/libstemmer.o $(RUNTIME_OBJECTS) $(C_LIB_OBJECTS)
	$(AR) $(ARFLAGS_)$@ $^

examples/%.o: examples/%.c
	$(CC) $(CFLAGS) $(INCLUDES) $(CPPFLAGS) -c $(o_for_obj) $@ $<

stemwords$(EXEEXT): $(STEMWORDS_OBJECTS) libstemmer.a
	$(CC) $(CFLAGS) $(LDFLAGS) $(o_for_exe) $@ $^

tests/%.o: tests/%.c
	$(CC) $(CFLAGS) $(INCLUDES) $(CPPFLAGS) -c $(o_for_obj) $@ $<

stemtest$(EXEEXT): $(STEMTEST_OBJECTS) libstemmer.a
	$(CC) $(CFLAGS) $(LDFLAGS) $(o_for_exe) $@ $^

$(c_src_dir)/stem_UTF_8_%.c $(c_src_dir)/stem_UTF_8_%.h: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(c_src_dir)
	$(SNOWBALL_COMPILE) $< -o $@ -eprefix $*_UTF_8_ -r ../runtime -u

$(c_src_dir)/stem_KOI8_R_%.c $(c_src_dir)/stem_KOI8_R_%.h: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(c_src_dir)
	$(SNOWBALL_COMPILE) charsets/KOI8-R.sbl $< -o $@ -eprefix $*_KOI8_R_ -r ../runtime

$(c_src_dir)/stem_ISO_8859_1_%.c $(c_src_dir)/stem_ISO_8859_1_%.h: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(c_src_dir)
	$(SNOWBALL_COMPILE) $< -o $@ -eprefix $*_ISO_8859_1_ -r ../runtime

$(c_src_dir)/stem_ISO_8859_2_%.c $(c_src_dir)/stem_ISO_8859_2_%.h: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(c_src_dir)
	$(SNOWBALL_COMPILE) charsets/ISO-8859-2.sbl $< -o $@ -eprefix $*_ISO_8859_2_ -r ../runtime

$(c_src_dir)/stem_%.o: $(c_src_dir)/stem_%.c $(c_src_dir)/stem_%.h
	$(CC) $(CFLAGS) $(INCLUDES) $(CPPFLAGS) -c $(o_for_obj) $@ $<

# C++

$(cxx_src_dir)/factory.h: libstemmer/modules.txt
	$(cxx_src_dir)/generate_factory.pl $< > $@

$(cxx_src_dir)/stemwords$(EXEEXT): $(CXX_STEMWORDS_OBJECTS) $(CXX_RUNTIME_OBJECTS) $(CXX_OBJECTS)
	$(CXX) $(CXXFLAGS) $(LDFLAGS) -o $@ $^

$(cxx_src_dir)/%_stemmer.cxx $(cxx_src_dir)/%_stemmer.h: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(cxx_src_dir)
	$(SNOWBALL_COMPILE) -c++ -cheader '"stemmer.h"' $< -o $@ -r ../runtime $(cxx_encoding_opt)

$(cxx_src_dir)/%stemmer.o: $(cxx_src_dir)/%stemmer.h

$(cxx_src_dir)/%.o: $(cxx_src_dir)/%.cxx
	$(CXX) $(CXXFLAGS) $(INCLUDES) $(CPPFLAGS) -c -o $@ $<

$(cxx_src_dir)/stemmer.cxx: GNUmakefile $(cxx_src_dir)/generate_algorithms.pl $(MODULES)
	$(cxx_src_dir)/generate_algorithms.pl $@ $(MODULES)

$(cxx_src_dir)/snowball_runtime.cxx: runtime/snowball_runtime.c

# C#

csharp_stemwords$(EXEEXT): $(CSHARP_STEMWORDS_SOURCES) $(CSHARP_RUNTIME_SOURCES) $(CSHARP_SOURCES)
	$(MCS) -unsafe -target:exe -out:$@ $(CSHARP_STEMWORDS_SOURCES) $(CSHARP_RUNTIME_SOURCES) $(CSHARP_SOURCES)

$(csharp_src_dir)/%Stemmer.generated.cs: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(csharp_src_dir)
	$(SNOWBALL_COMPILE) $< -csharp -o $@

# Dart

dart/lib/src/algorithms.dart: dart/generate_algorithms.pl libstemmer/modules.txt
	dart/generate_algorithms.pl $(libstemmer_algorithms) > $@

$(dart_src_dir)/%_stemmer.dart: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(dart_src_dir)
	$(SNOWBALL_COMPILE) $< -dart -o $@ -p SnowballStemmer

# Go

$(go_src_main_dir)/stemwords/algorithms.go: go/stemwords/generate.go $(MODULES)
	@echo "Generating algorithms.go"
	@cd go/stemwords && $(go) generate

$(go_src_dir)/%_stemmer.go: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(go_src_dir)/$*
	$(SNOWBALL_COMPILE) $< -go -o "$(go_src_dir)/$*/$*_stemmer" -P $*
	$(gofmt) -s -w $(go_src_dir)/$*/$*_stemmer.go

# Java

$(java_src_dir)/%Stemmer.java: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(java_src_dir)
	$(SNOWBALL_COMPILE) $< -java -o $@ -p org.tartarus.snowball.SnowballStemmer

# Javascript

$(js_output_dir)/%-stemmer.js: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(js_output_dir)
	$(SNOWBALL_COMPILE) $< -js -o $@

$(js_output_dir)/base-stemmer.js: $(js_runtime_dir)/base-stemmer.js
	@mkdir -p $(js_output_dir)
	cp $< $@

# Pascal

pascal/stemwords.dpr: pascal/stemwords-template.dpr $(MODULES)
	pascal/generate.pl $(ISO_8859_1_algorithms) < pascal/stemwords-template.dpr > $@

pascal/stemwords: $(PASCAL_STEMWORDS_SOURCES) $(PASCAL_RUNTIME_SOURCES) $(PASCAL_SOURCES)
	$(FPC) $(FPC_FLAGS) -o$@ -Mdelphi $(PASCAL_STEMWORDS_SOURCES)

$(pascal_src_dir)/%Stemmer.pas: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(pascal_src_dir)
	$(SNOWBALL_COMPILE) $< -pascal -o $@

# PHP

$(php_output_dir)/%-stemmer.php: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(php_output_dir)
	$(SNOWBALL_COMPILE) $< -php -o $@

$(php_output_dir)/base-stemmer.php: $(php_runtime_dir)/base-stemmer.php
	@mkdir -p $(php_output_dir)
	cp $< $@

# Python

$(python_output_dir)/%_stemmer.py: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(python_output_dir)
	$(SNOWBALL_COMPILE) $< -python -eprefix _ -o $@

$(python_output_dir)/__init__.py: python/create_init.py $(libstemmer_algorithms:%=$(python_output_dir)/%_stemmer.py)
	$(python) python/create_init.py $(python_output_dir)

# Rust

$(rust_src_dir)/%_stemmer.rs: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(rust_src_dir)
	$(SNOWBALL_COMPILE) $< -rust -o $@

# Zig

$(zig_src_dir)/%_stemmer.zig: $(ALGORITHMS)/%.sbl snowball$(EXEEXT)
	@mkdir -p $(zig_src_dir)
	$(SNOWBALL_COMPILE) $< -zig -o $@

$(zig_src_dir)/algorithms.zig: zig/generate_algorithms.pl libstemmer/modules.txt
	zig/generate_algorithms.pl $(libstemmer_algorithms) > $@

.PHONY: dist dist_snowball dist_libstemmer_c dist_libstemmer_csharp dist_libstemmer_dart dist_libstemmer_java dist_libstemmer_js dist_libstemmer_python dist_libstemmer_php

# Make a full source distribution
dist: dist_snowball dist_libstemmer_c dist_libstemmer_csharp dist_libstemmer_dart dist_libstemmer_java dist_libstemmer_js dist_libstemmer_python dist_libstemmer_php

# Make a distribution of all the sources involved in snowball
dist_snowball: $(COMPILER_SOURCES) $(COMPILER_HEADERS) \
	    $(RUNTIME_SOURCES) $(RUNTIME_HEADERS) \
	    $(LIBSTEMMER_SOURCES) \
	    $(LIBSTEMMER_UTF8_SOURCES) \
            $(LIBSTEMMER_HEADERS) \
	    $(LIBSTEMMER_EXTRA) \
	    $(ALL_ALGORITHM_FILES) $(STEMWORDS_SOURCES) $(STEMTEST_SOURCES) \
	    $(COMMON_FILES) \
	    GNUmakefile README.rst doc/TODO libstemmer/mkmodules.pl
	destname=snowball-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	for file in $^; do \
	  dir=`dirname $$file` && \
	  mkdir -p $${dest}/$${dir} && \
	  cp -a $${file} $${dest}/$${dir} || exit 1 ; \
	done && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

# Make a distribution of all the sources required to compile the C library.
dist_libstemmer_c: \
            $(RUNTIME_SOURCES) \
            $(RUNTIME_HEADERS) \
            $(LIBSTEMMER_SOURCES) \
            $(LIBSTEMMER_UTF8_SOURCES) \
            $(LIBSTEMMER_HEADERS) \
            $(LIBSTEMMER_EXTRA) \
	    $(C_LIB_SOURCES) \
            $(C_LIB_HEADERS) \
	    $(COMMON_FILES) \
            libstemmer/mkinc.mak \
            libstemmer/mkinc_utf8.mak
	destname=libstemmer_c-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	cp -a doc/libstemmer_c_README $${dest}/README && \
	mkdir -p $${dest}/examples && \
	cp -a examples/stemwords.c $${dest}/examples && \
	mkdir -p $${dest}/$(c_src_dir) && \
	cp -a $(C_LIB_SOURCES) $(C_LIB_HEADERS) $${dest}/$(c_src_dir) && \
	mkdir -p $${dest}/runtime && \
	cp -a $(RUNTIME_SOURCES) $(RUNTIME_HEADERS) $${dest}/runtime && \
	mkdir -p $${dest}/libstemmer && \
	cp -a $(LIBSTEMMER_SOURCES) $(LIBSTEMMER_UTF8_SOURCES) $(LIBSTEMMER_HEADERS) $(LIBSTEMMER_EXTRA) $${dest}/libstemmer && \
	mkdir -p $${dest}/include && \
	mv $${dest}/libstemmer/libstemmer.h $${dest}/include && \
	(cd $${dest} && \
	 echo "README.rst" >> MANIFEST && \
	 ls $(c_src_dir)/*.c $(c_src_dir)/*.h >> MANIFEST && \
	 ls runtime/*.c runtime/*.h >> MANIFEST && \
	 ls libstemmer/*.c libstemmer/*.h >> MANIFEST && \
	 ls include/*.h >> MANIFEST) && \
        cp -a libstemmer/mkinc.mak libstemmer/mkinc_utf8.mak $${dest}/ && \
	cp -a $(COMMON_FILES) $${dest} && \
	echo 'include mkinc.mak' >> $${dest}/Makefile && \
	echo 'ifeq ($$(OS),Windows_NT)' >> $${dest}/Makefile && \
	echo 'EXEEXT=.exe' >> $${dest}/Makefile && \
	echo 'endif' >> $${dest}/Makefile && \
	echo 'CFLAGS=-O2' >> $${dest}/Makefile && \
	echo 'CPPFLAGS=-Iinclude' >> $${dest}/Makefile && \
	echo 'ARFLAGS=-cr' >> $${dest}/Makefile && \
	echo 'all: libstemmer.a stemwords$$(EXEEXT)' >> $${dest}/Makefile && \
	echo 'libstemmer.a: $$(snowball_sources:.c=.o)' >> $${dest}/Makefile && \
	echo '	$$(AR) $(ARFLAGS) $$@ $$^' >> $${dest}/Makefile && \
	echo 'stemwords$$(EXEEXT): examples/stemwords.o libstemmer.a' >> $${dest}/Makefile && \
	echo '	$$(CC) $$(CFLAGS) -o $$@ $$^' >> $${dest}/Makefile && \
	echo 'clean:' >> $${dest}/Makefile && \
	echo '	rm -f stemwords$$(EXEEXT) libstemmer.a *.o $(c_src_dir)/*.o examples/*.o runtime/*.o libstemmer/*.o' >> $${dest}/Makefile && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

# Make a distribution of all the sources required to compile the C# library.
dist_libstemmer_csharp: $(RUNTIME_SOURCES) $(RUNTIME_HEADERS) \
	    $(COMMON_FILES) \
            $(LIBSTEMMER_EXTRA) \
	    $(CSHARP_SOURCES)
	destname=libstemmer_csharp-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	cp -a doc/libstemmer_csharp_README $${dest}/README && \
	mkdir -p $${dest}/$(csharp_src_dir) && \
	cp -a $(CSHARP_SOURCES) $${dest}/$(csharp_src_dir) && \
	mkdir -p $${dest}/$(csharp_src_main_dir) && \
	cp -a $(CSHARP_RUNTIME_SOURCES) $${dest}/$(csharp_src_main_dir) && \
	mkdir -p $${dest}/$(csharp_sample_dir) && \
	cp -a $(CSHARP_STEMWORDS_SOURCES) $${dest}/$(csharp_sample_dir) && \
	cp -a $(COMMON_FILES) $${dest} && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

# Make a distribution of all the sources required to compile the Dart library.
dist_libstemmer_dart: $(RUNTIME_SOURCES) $(RUNTIME_HEADERS) \
	    $(COMMON_FILES) \
            $(LIBSTEMMER_EXTRA) \
	    $(DART_SOURCES)
	destname=libstemmer_dart-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	mkdir -p $${dest}/$(dart_package_dir) && \
	mkdir -p $${dest}/$(dart_src_dir) && \
	mkdir -p $${dest}/$(dart_runtime_dir) && \
	mkdir -p $${dest}/$(dart_src_main_dir) && \
	mkdir -p $${dest}/$(dart_example_dir) && \
	cp -a doc/libstemmer_dart_README $${dest}/$(dart_package_dir)/README.md && \
	cp -a $(DART_SOURCES) $${dest}/$(dart_src_dir) && \
	cp -a $(DART_RUNTIME_SOURCES) $${dest}/$(dart_runtime_dir) && \
	cp -a $(DART_PACKAGE_SOURCES) $${dest}/$(dart_src_main_dir) && \
	cp -a $(DART_TEST_SOURCES) $${dest}/$(dart_example_dir) && \
	cp -a $(DART_PACKAGE_FILES) $${dest}/$(dart_package_dir) && \
	cp -a $(COMMON_FILES) $${dest}/$(dart_package_dir) && \
	mv $${dest}/$(dart_package_dir)/COPYING $${dest}/$(dart_package_dir)/LICENSE && \
	mv $${dest}/$(dart_package_dir)/NEWS $${dest}/$(dart_package_dir)/CHANGELOG.md && \
	(cd $${dest} && \
	 echo "$${dart_src_main_dir}/README.md" >> MANIFEST && \
	 ls $(dart_src_dir)/*.dart >> MANIFEST && \
	 ls $(dart_src_main_dir)/*.dart >> MANIFEST && \
	 ls $(dart_runtime_dir)/*.dart >> MANIFEST) && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

# Make a distribution of all the sources required to compile the Java library.
dist_libstemmer_java: $(RUNTIME_SOURCES) $(RUNTIME_HEADERS) \
	    $(COMMON_FILES) \
            $(LIBSTEMMER_EXTRA) \
	    $(JAVA_SOURCES)
	destname=libstemmer_java-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	cp -a doc/libstemmer_java_README $${dest}/README && \
	mkdir -p $${dest}/$(java_src_dir) && \
	cp -a $(JAVA_SOURCES) $${dest}/$(java_src_dir) && \
	mkdir -p $${dest}/$(java_src_main_dir) && \
	cp -a $(JAVA_RUNTIME_SOURCES) $${dest}/$(java_src_main_dir) && \
	cp -a $(COMMON_FILES) $${dest} && \
	(cd $${dest} && \
	 echo "README" >> MANIFEST && \
	 ls $(java_src_dir)/*.java >> MANIFEST && \
	 ls $(java_src_main_dir)/*.java >> MANIFEST) && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

dist_libstemmer_js: $(JS_SOURCES) $(COMMON_FILES)
	destname=jsstemmer-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	mkdir -p $${dest}/$(js_runtime_dir) && \
	mkdir -p $${dest}/$(js_sample_dir) && \
	cp -a doc/libstemmer_js_README $${dest}/README.rst && \
	cp -a $(COMMON_FILES) $${dest} && \
	cp -a $(JS_RUNTIME_SOURCES) $${dest}/$(js_runtime_dir) && \
	cp -a $(JS_SAMPLE_SOURCES) $${dest}/$(js_sample_dir) && \
	cp -a $(JS_SOURCES) $${dest}/$(js_runtime_dir) && \
	(cd $${dest} && \
	 ls README.rst $(COMMON_FILES) $(js_runtime_dir)/*.js $(js_sample_dir)/*.js > MANIFEST) && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

dist_libstemmer_php: $(PHP_SOURCES) $(COMMON_FILES)
	destname=libstemmer_php-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	mkdir -p $${dest}/$(php_runtime_dir) && \
	cp -a doc/libstemmer_php_README $${dest}/README.rst && \
	cp -a $(COMMON_FILES) $${dest} && \
	cp -a $(PHP_RUNTIME_SOURCES) $${dest}/$(php_runtime_dir) && \
	cp -a $(PHP_SOURCES) $${dest}/$(php_runtime_dir) && \
	(cd $${dest} && \
	 ls README.rst $(COMMON_FILES) $(php_runtime_dir)/*.php > MANIFEST) && \
	(cd dist && tar zcf $${destname}$(tarball_ext) $${destname}) && \
	rm -rf $${dest}

dist_libstemmer_python: $(PYTHON_SOURCES) $(COMMON_FILES)
	destname=snowballstemmer-$(SNOWBALL_VERSION); \
	dest=dist/$${destname}; \
	rm -rf $${dest} && \
	rm -f $${dest}$(tarball_ext) && \
	mkdir -p $${dest} && \
	mkdir -p $${dest}/src/$(python_runtime_dir) && \
	mkdir -p $${dest}/src/$(python_sample_dir) && \
	cp $(MODULES) $${dest} && \
	cp doc/libstemmer_python_README $${dest}/README.rst && \
	cp -a $(PYTHON_SOURCES) $${dest}/src/$(python_runtime_dir) && \
	cp -a $(PYTHON_SAMPLE_SOURCES) $${dest}/src/$(python_sample_dir) && \
	cp -a $(PYTHON_RUNTIME_SOURCES) $${dest}/src/$(python_runtime_dir) && \
	cp -a $(COMMON_FILES) $(PYTHON_PACKAGE_FILES) $${dest} && \
	(cd $${dest} && $(python) -m build && cp dist/*.tar.gz dist/*.whl ..) && \
	rm -rf $${dest}

###############################################################################
# Ada
###############################################################################

.PHONY: ada check_ada do_check_ada

ada: ada/bin/stemwords

check_ada: ada
	$(MAKE) do_check_ada

do_check_ada: $(libstemmer_algorithms:%=check_ada_%)

check_ada_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Ada"
	@cd ada && if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	  ./bin/stemwords $* /dev/stdin $(PWD)/tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - $(PWD)/tmp.txt; \
	else \
	  ./bin/stemwords $* $</voc.txt /dev/stdout |\
	      $(DIFF) -u $</output.txt -; \
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

$(ada_src_dir)/stemmer-factory.ads $(ada_src_dir)/stemmer-factory.adb: ada/bin/generate $(MODULES)
	cd $(ada_src_dir) && ../bin/generate $(libstemmer_algorithms)

ada/bin/generate: ada/generate.gpr ada/generate/generate.adb
	cd ada && $(gprbuild) -Pgenerate -p

ada/bin/stemwords: ada/stemwords.gpr $(ADA_SOURCES) ada/src/stemmer.adb ada/src/stemmer.ads ada/src/stemwords.adb
	cd ada && $(gprbuild) -Pstemwords -p

CLEANDIRS += $(ada_src_dir) ada/bin ada/obj

###############################################################################
# C
###############################################################################

.PHONY: check check_compilertest check_stemtest check_utf8 check_iso_8859_1 check_iso_8859_2 check_koi8r

# We don't run these when runtime tests are enabled (for stemtest, because it
# contains tests of the shipped algorithms; for compilertest, because it is
# orthogonal to the algorithms and so redundant to run it in both
# configuations).
EXTRA_TESTS ?= check_compilertest check_stemtest

check: $(EXTRA_TESTS) check_utf8 check_iso_8859_1 check_iso_8859_2 check_koi8r

check_compilertest: tests/compilertest
	cd tests && ./compilertest

check_stemtest: stemtest$(EXEEXT)
	./stemtest

check_utf8: $(libstemmer_algorithms:%=check_utf8_%)

check_iso_8859_1: $(ISO_8859_1_algorithms:%=check_iso_8859_1_%)

check_iso_8859_2: $(ISO_8859_2_algorithms:%=check_iso_8859_2_%)

check_koi8r: $(KOI8_R_algorithms:%=check_koi8r_%)

# Allows e.g. make RUN_STEMWORDS='valgrind ./stemwords' check
RUN_STEMWORDS = ./stemwords

check_utf8_%: $(STEMMING_DATA)/% stemwords$(EXEEXT)
	@echo "Checking output of $* stemmer with UTF-8"
	@if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz'|$(RUN_STEMWORDS) -c UTF_8 -l $* -o tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - tmp.txt; \
	else \
	  $(RUN_STEMWORDS) -c UTF_8 -l $* -i $</voc.txt |\
	  $(TEE_TO_TMP_TXT) \
	  $(DIFF) -u $</output.txt -; \
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi
	@$(CLEAN_TMP_TXT)

check_iso_8859_1_%: $(STEMMING_DATA)/% stemwords$(EXEEXT)
	@echo "Checking output of $* stemmer with ISO_8859_1"
	@$(ICONV) -f UTF-8 -t ISO-8859-1 '$</voc.txt' |\
	    $(RUN_STEMWORDS) -c ISO_8859_1 -l $* |\
	    $(ICONV) -f ISO-8859-1 -t UTF-8 |\
	    $(DIFF) -u '$</output.txt' -

check_iso_8859_2_%: $(STEMMING_DATA)/% stemwords$(EXEEXT)
	@echo "Checking output of $* stemmer with ISO_8859_2"
	@$(ICONV) -f UTF-8 -t ISO-8859-2 '$</voc.txt' |\
	    $(RUN_STEMWORDS) -c ISO_8859_2 -l $* |\
	    $(ICONV) -f ISO-8859-2 -t UTF-8 |\
	    $(DIFF) -u '$</output.txt' -

check_koi8r_%: $(STEMMING_DATA)/% stemwords$(EXEEXT)
	@echo "Checking output of $* stemmer with KOI8R"
	@$(ICONV) -f UTF-8 -t KOI8-R '$</voc.txt' |\
	    $(RUN_STEMWORDS) -c KOI8_R -l $* |\
	    $(ICONV) -f KOI8-R -t UTF-8 |\
	    $(DIFF) -u '$</output.txt' -

CLEANDIRS += $(c_src_dir)

###############################################################################
# C++
###############################################################################

.PHONY: cxx check_cxx do_check_cxx

cxx: $(CXX_SOURCES) $(CXX_HEADERS) $(cxx_src_dir)/stemwords$(EXEEXT)

check_cxx: cxx
	$(MAKE) do_check_cxx

do_check_cxx: $(libstemmer_algorithms:%=check_cxx_%)

check_cxx_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for C++"
	@if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	    $(cxx_src_dir)/stemwords -l $* -o tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - tmp.txt; \
	else \
	  $(cxx_src_dir)/stemwords -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANFILES += $(CXX_SOURCES) $(CXX_HEADERS) cxx/*.o \
	      $(cxx_src_dir)/stemmer.cxx $(cxx_src_dir)/stemwords$(EXEEXT)

###############################################################################
# C#
###############################################################################

.PHONY: csharp check_csharp do_check_csharp

csharp: csharp_stemwords$(EXEEXT)

check_csharp: csharp
	$(MAKE) do_check_csharp

do_check_csharp: $(libstemmer_algorithms:%=check_csharp_%)

check_csharp_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for C#"
	@if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	    $(MONO) csharp_stemwords$(EXEEXT) -l $* -o tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - tmp.txt; \
	else \
	  $(MONO) csharp_stemwords$(EXEEXT) -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANFILES += $(CSHARP_SOURCES) csharp_stemwords$(EXEEXT)

###############################################################################
# Dart
###############################################################################

.PHONY: dart check_dart do_check_dart

.SUFFIXES: .dart

dart: $(DART_SOURCES) dart/.dart_deps

dart/.dart_deps: dart/pubspec.yaml
	@echo "Fetching Dart package dependencies..."
	@cd dart && $(DART) pub get
	@touch $@

check_dart: dart
	$(MAKE) do_check_dart

do_check_dart: $(libstemmer_algorithms:%=check_dart_%)

check_dart_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Dart"
	@cd dart && if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	    $(DART) run $(DART_RUN_FLAGS) example/test_app.dart $* -o $(PWD)/tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - $(PWD)/tmp.txt; \
	else \
	  $(DART) run $(DART_RUN_FLAGS) example/test_app.dart $* $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANDIRS += $(dart_src_dir) dart/.dart_tool
CLEANFILES += $(dart_runtime_dir)/algorithms.dart dart/.dart_deps dart/pubspec.lock

###############################################################################
# Go
###############################################################################

.PHONY: go check_go do_check_go

go: $(GO_SOURCES)

check_go: go
	$(MAKE) do_check_go

do_check_go: $(libstemmer_algorithms:%=check_go_%)

check_go_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Go"
	@cd go && if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	      $(go) run $(goflags) -l $* -o $(PWD)/tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - $(PWD)/tmp.txt; \
	else \
	  $(go) run $(goflags) -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANDIRS += $(go_src_dir)
CLEANFILES += $(go_src_main_dir)/stemwords/algorithms.go

###############################################################################
# Java
###############################################################################

.PHONY: java check_java do_check_java

.SUFFIXES: .class .java

java: $(JAVA_CLASSES) $(JAVA_RUNTIME_CLASSES)

.java.class:
	cd java && $(JAVAC) $(JAVACFLAGS) $(patsubst java/%,%,$<)

check_java: java
	$(MAKE) do_check_java

do_check_java: $(libstemmer_algorithms:%=check_java_%)

check_java_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Java"
	@cd java && if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	    $(JAVA) org/tartarus/snowball/TestApp $* -o $(PWD)/tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - $(PWD)/tmp.txt; \
	else \
	  $(JAVA) org/tartarus/snowball/TestApp $* $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANDIRS += $(java_src_dir)
CLEANFILES += $(JAVA_RUNTIME_CLASSES)

###############################################################################
# Javascript
###############################################################################

.PHONY: js check_js do_check_js

js: $(JS_SOURCES)

check_js: js
	$(MAKE) do_check_js

do_check_js: $(libstemmer_algorithms:%=check_js_%)

check_js_%: export NODE_PATH=$(js_output_dir)
check_js_%: $(STEMMING_DATA)/%
	@echo "Checking output of $* stemmer for JS"
	@if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	      $(JSRUN) javascript/stemwords.js -l $* -o tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - tmp.txt; \
	else \
	  $(JSRUN) javascript/stemwords.js -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANDIRS += $(js_output_dir)

###############################################################################
# Pascal
###############################################################################

.PHONY: pascal check_pascal do_check_pascal

pascal: pascal/stemwords

check_pascal: pascal
	$(MAKE) do_check_pascal

do_check_pascal: $(ISO_8859_1_algorithms:%=check_pascal_%)

check_pascal_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer with ISO_8859_1 for Pascal"
	@$(ICONV) -f UTF-8 -t ISO-8859-1 '$</voc.txt' |\
	    ./pascal/stemwords -l $* |\
	    $(ICONV) -f ISO-8859-1 -t UTF-8 |\
	    $(DIFF) -u $</output.txt -

CLEANFILES += $(PASCAL_SOURCES) pascal/stemwords.dpr pascal/stemwords pascal/*.o pascal/*.ppu

###############################################################################
# PHP
###############################################################################

.PHONY: php check_php do_check_php

php: $(PHP_SOURCES)

check_php: php
	$(MAKE) do_check_php

do_check_php: $(libstemmer_algorithms:%=check_php_%)

check_php_%: export PHP_PATH=$(php_output_dir)
check_php_%: $(STEMMING_DATA)/%
	@echo "Checking output of $* stemmer for PHP"
	@if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	      $(PHP) php/stemwords.php $* > tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - tmp.txt; \
	else \
	  $(PHP) php/stemwords.php $* < $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANDIRS += $(php_output_dir)

###############################################################################
# Python
###############################################################################

.PHONY: python check_python do_check_python

python: check_python_stemwords

check_python: python
	$(MAKE) $(libstemmer_algorithms:%=check_python_%)

check_python_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Python$(if $(THIN_FACTOR), (THIN_FACTOR=$(THIN_FACTOR)))"
	@cd python_check && if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' $(THIN_TEST_DATA) |\
	      $(python) stemwords.py -c utf8 -l $* -o $(PWD)/tmp.txt; \
	  gzip -dc '$</output.txt.gz' $(THIN_TEST_DATA)|$(DIFF) -u - $(PWD)/tmp.txt; \
	else \
	  $(python) stemwords.py -c utf8 -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

check_python_stemwords: $(PYTHON_STEMWORDS_SOURCE) $(PYTHON_SOURCES)
	mkdir -p python_check
	mkdir -p python_check/snowballstemmer
	cp -a $(PYTHON_RUNTIME_SOURCES) python_check/snowballstemmer
	cp -a $(PYTHON_SOURCES) python_check/snowballstemmer
	cp -a $(PYTHON_STEMWORDS_SOURCE) python_check/

CLEANDIRS += python_check $(python_output_dir)

###############################################################################
# Rust
###############################################################################

.PHONY: rust check_rust do_check_rust

rust: $(RUST_SOURCES)

check_rust: rust
	$(MAKE) do_check_rust

do_check_rust: $(libstemmer_algorithms:%=check_rust_%)

check_rust_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Rust"
	@cd rust && if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	      $(cargo) run $(cargoflags) -- -l $* -o $(PWD)/tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - $(PWD)/tmp.txt; \
	else \
	  $(cargo) run $(cargoflags) -- -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANFILES += $(RUST_SOURCES) rust/Cargo.lock
CLEANDIRS += rust/target

###############################################################################
# Zig
###############################################################################

.PHONY: zig check_zig do_check_zig

zig: $(ZIG_SOURCES)

zig/stemwords$(EXEEXT): $(ZIG_SOURCES) zig/stemwords.zig zig/env.zig
	cd $(zig_src_dir) && $(zig) build-exe -OReleaseFast stemwords.zig

check_zig: zig zig/stemwords$(EXEEXT)
	$(MAKE) do_check_zig

do_check_zig: $(libstemmer_algorithms:%=check_zig_%)

check_zig_%: $(STEMMING_DATA_ABS)/%
	@echo "Checking output of $* stemmer for Zig"
	@if test -f '$</voc.txt.gz' ; then \
	  gzip -dc '$</voc.txt.gz' |\
	      ./zig/stemwords$(EXEEXT) -l $* -o tmp.txt; \
	  gzip -dc '$</output.txt.gz'|$(DIFF) -u - tmp.txt; \
	else \
	  ./zig/stemwords$(EXEEXT) -l $* -i $</voc.txt |\
	      $(DIFF) -u $</output.txt - ;\
	fi
	@if test -f '$</voc.txt.gz' ; then rm tmp.txt ; fi

CLEANFILES += $(ZIG_SOURCES) zig/stemwords$(EXEEXT)

###############################################################################
# Runtime tests
###############################################################################

# Runtime test integration is currently a bit clunky, and you need to switch
# your tree to a different state to run runtime tests.
#
# make setup_runtime_tests
#
# Then targets like `check_utf8`, `check_python`, etc will run the runtime
# tests for a particular target language.
#
# Once you're done, switch the tree back to the normal state:
#
# make clean_runtime_tests

.PHONY: setup_runtime_tests clean_runtime_tests

RUNTIME_DATA_DIR := tmp_runtime_tests_snowball_data

setup_runtime_tests: clean_runtime_tests
	mkdir $(RUNTIME_DATA_DIR)
	r=$$PWD/$(RUNTIME_DATA_DIR) ;\
	cd tests/runtime && for t in *.sbl ; do \
	  d=`echo "$$t"|sed 's/\.sbl$$//'` ;\
	  mkdir $$r/$$d ;\
	  echo ok > $$r/$$d/voc.txt ;\
	  if [ -f $$d.out ] ; then cp $$d.out $$r/$$d/output.txt ; else echo ok > $$r/$$d/output.txt ; fi ;\
	  echo "$$d UTF_8,ISO_8859_1 $$d" >> $$r/modules.txt ;\
	done
	printf '%s:=%s\n' \
	  ALGORITHMS 'tests/runtime' \
	  BASELINE 'rbaseline' \
	  EXTRA_TESTS '' \
	  MODULES '$(RUNTIME_DATA_DIR)/modules.txt' \
	  other_algorithms '' \
	  SNOWBALL_FLAGS '-comments' \
	  STEMMING_DATA '$(RUNTIME_DATA_DIR)' \
	  THIN_FACTOR '' \
	  > overrides.mk
	rm -f algorithms.mk
	$(MAKE) algorithms.mk

clean_runtime_tests: clean
	rm -rf $(RUNTIME_DATA_DIR) overrides.mk
