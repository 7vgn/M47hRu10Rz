# Compiling LaTeX files
TikZ externalisation is used to speed up compile time. The first compilation is very slow but subsequent  ones use pre-rendered images stored in the TikZ/ subdirectory. 

Compile command:
 pdflatex -shell-escape &lt;Filename&gt;.tex
