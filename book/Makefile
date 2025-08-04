ENTRY_NAME := main
BIB_FILE := bibliography.bib
MAIN_FILE := $(ENTRY_NAME).tex
OUTPUT := output

FEEDBACK_DIR := feedback

PDF := $(OUTPUT)?$(ENTRY_NAME).pdf

LATEX_FLAGS := -file-line-error -halt-on-error -interaction=nonstopmode -synctex=1 -output-directory=$(OUTPUT)

all: $(PDF)

$(PDF): $(MAIN_FILE) $(BIB_FILE) | $(OUTPUT) $(FEEDBACK_DIR)
	pdflatex $(LATEX_FLAGS) $(MAIN_FILE)
	biber -output-directory=$(OUTPUT) $(ENTRY_NAME).bcf  
	pdflatex $(LATEX_FLAGS) $(MAIN_FILE)

$(MAIN_FILE):
	touch $@

$(OUTPUT):
	mkdir -p $@

$(FEEDBACK_DIR):
	mkdir -p $@

$(BIB_FILE):
	touch $@

.PHONY: clean

clean: $(OUTPUT)
	rm -rf $(OUTPUT)/*
