# Build HTML renderings of the Encove specifications with rfc-tools
# (https://github.com/djc/rfc-tools), a Rust port of kramdown-rfc and xml2rfc.
#
# Sources are kramdown-rfc Markdown files in this directory. Output goes to
# build/, which is ignored by git.
#
#   make            build HTML for every spec, plus an index page
#   make xml        build RFCXML for every spec
#   make refs       fetch the bibxml references the specs cite
#   make clean      remove build output (keeps fetched references)
#   make distclean  also remove fetched references, so they are fetched again

RFC_TOOLS ?= rfc-tools
CURL ?= curl -fsSL --retry 3
BUILD ?= build
REFCACHE ?= .refcache

SOURCES := $(filter-out README.md,$(wildcard *.md))
NAMES := $(SOURCES:.md=)
HTML := $(addprefix $(BUILD)/,$(NAMES:=.html))
XML := $(addprefix $(BUILD)/,$(NAMES:=.xml))

# rfc-tools doesn't fetch references itself: it reads them from $(REFCACHE),
# named as kramdown-rfc names them. Collect every RFC and Internet-Draft the
# sources mention (a stray match only costs a download), plus RFC 2119 and
# RFC 8174 for the BCP 14 boilerplate.
CITED := $(shell grep -ohE 'RFC[0-9]+|I-D\.[A-Za-z0-9-]*[A-Za-z0-9]' $(SOURCES) /dev/null)
CITED += $(if $(shell grep -l bcp14 $(SOURCES) /dev/null),RFC2119 RFC8174)
REFS := $(addprefix $(REFCACHE)/,$(sort \
	$(patsubst RFC%,reference.RFC.%.xml,$(filter RFC%,$(CITED))) \
	$(patsubst I-D.%,reference.I-D.%.xml,$(filter I-D.%,$(CITED)))))

.PHONY: all html xml refs clean distclean
.DELETE_ON_ERROR:

all: html
html: $(HTML) $(BUILD)/index.html
xml: $(XML)
refs: $(REFS)

$(BUILD) $(REFCACHE):
	mkdir -p $@

$(REFCACHE)/reference.RFC.%.xml: | $(REFCACHE)
	$(CURL) -o $@ https://bib.ietf.org/public/rfc/bibxml/reference.RFC.$*.xml

$(REFCACHE)/reference.I-D.%.xml: | $(REFCACHE)
	$(CURL) -o $@ https://datatracker.ietf.org/doc/bibxml3/draft-$*.xml

$(BUILD)/%.html: %.md $(REFS) | $(BUILD)
	$(RFC_TOOLS) html --refcache $(REFCACHE) -o $@ $<

$(BUILD)/%.xml: %.md $(REFS) | $(BUILD)
	$(RFC_TOOLS) xml --refcache $(REFCACHE) -o $@ $<

# A landing page that links each spec, for GitHub Pages. It uses the style
# sheet that rfc-tools embeds in every rendering, taken from the first one so
# the two can't drift apart.
$(BUILD)/xml2rfc.css: $(firstword $(HTML))
	sed -n '/<style type="text\/css">/,/<\/style>/p' $< \
	  | sed -e '1s/.*<style[^>]*>//' -e '$$s/<\/style>.*//' > $@

$(BUILD)/index.html: $(SOURCES) $(BUILD)/xml2rfc.css Makefile | $(BUILD)
	{ printf '<!DOCTYPE html>\n<html lang="en">\n<head>\n<meta charset="utf-8">\n'; \
	  printf '<meta content="initial-scale=1.0" name="viewport">\n'; \
	  printf '<title>Encove Specifications</title>\n'; \
	  printf '<link href="xml2rfc.css" rel="stylesheet" type="text/css">\n</head>\n'; \
	  printf '<body class="xml2rfc">\n<h1 id="title">Encove Specifications</h1>\n'; \
	  printf '<section>\n<h2>Documents</h2>\n<dl class="dlNewline">\n'; \
	  for f in $(SOURCES); do \
	    t=$$(sed -n 's/^title: *"\{0,1\}\([^"]*\)"\{0,1\} *$$/\1/p' $$f | head -n 1); \
	    d=$$(sed -n 's/^docname: *\(.*\)-latest *$$/\1/p' $$f | head -n 1); \
	    printf '<dt><a href="%s.html">%s</a></dt>\n<dd>%s</dd>\n' \
	      "$${f%.md}" "$${t:-$${f%.md}}" "$${d:-$$f}"; \
	  done; \
	  printf '</dl>\n</section>\n</body>\n</html>\n'; } > $@

clean:
	rm -rf $(BUILD)

distclean: clean
	rm -rf $(REFCACHE)
