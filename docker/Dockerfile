FROM debian:bullseye

RUN sed -i 's|http://deb.debian.org/debian-security|http://archive.debian.org/debian-security|g; s|http://security.debian.org/debian-security|http://archive.debian.org/debian-security|g' /etc/apt/sources.list \
    && apt-get -o Acquire::Check-Valid-Until=false update \
    && apt-get install -y --allow-unauthenticated \
        texlive-latex-base \
        texlive-latex-extra \
        texlive-lang-european \
        texlive-bibtex-extra \
        biber \
        git \
        texlive-xetex \
        python3-pip \
        latexmk \
    && pip install pygments \
    && rm -rf /var/lib/apt/lists/*

COPY fonts/ /usr/share/fonts/opentype