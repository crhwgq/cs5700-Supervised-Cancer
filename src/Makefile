# A Makefile for any interpreted language,
# to behave like the compiled languages.
SOURCES := $(wildcard *.py)
SVGS := $(SOURCES:%.py=../target/%.svg)

.PHONY: all
all: ../target/main.out ${SVGS}
	@echo "Your main.py is symlinked to target/main.out"
	@echo "To view CFGs of your code, open the following in a browser or Inkscape:"
	@ls ../target/*.svg

../target/main.out: *.py
	@rm -f ../target/main.out
	@cd ../target && ln -s ../src/main.* main.out

../target/%.svg: %.py
	@py2cfg --short --format svg --outfile ../target/$$(basename -s .svg $@) $<
