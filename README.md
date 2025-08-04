# LaTex Templates

This repository contains some of my preferred templates for bootstrapping a latex project. Make sure to install the following:

* `latex` compiler
* `biber` backend
* `make` for running the commands in the make file

Other nice to have utilities:

* bibliography manager, like JabRef or other tool
* pdf viewer, one that autoreloads on file change


## General Project Structure

Each template will roughly look like this: 

```
.
├── ATTRIBUTION.txt
├── bibliography.bib
├── LICENSE
├── main.tex
├── Makefile
└── output
    ├── [build files]
    ├── ...
    └── main.pdf

```

The `ATTRIBUTION.txt`, if it exists, will contain my best knowledge for where the template came from. Typically, I find cool templates on Overleaf, Stackoverflow, or other platforms.
To keep the source file clean, I specify the attribution in a separate file so that it is tracked by source control.

The `bibliography.bib` file will contain a minimal bib file to demonstrate a minimal working bibliography. I find it annoying to set up and a pain to recall how it works so I include it as a part of my template. The backend I use is `biber`, and the `Makefile` will reflect this.

The `main.tex` will contain the entrypoint for producing the document. There may be separate `chapters` or `sections` directory, which could be read into the entrypoint file via the `subfiles` package.

Each template will have a `Makefile` that will faciliate an easy, out of the box build script to produce the tex template. 

This repository is intended only to share reusable project templates. Any personal writings will reside in a separate git repistory.
