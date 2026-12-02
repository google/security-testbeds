# Miniconda base, so the image also carries a real conda installation with its
# own conda-meta directory. That lets the declarative extractor
# (python/condaenv) be compared against the installed-metadata extractor
# (python/condameta) on the same image.
FROM anaconda/miniconda@sha256:60deefe8646e7e91d75618e33749153f925538fba1e6160fe033882c973a331b

# environment.yml is a declarative manifest: it is committed next to the source
# code and is present long before anything is installed. The testbed therefore
# ships the manifests at the kind of paths they occupy in the real world, a
# source checkout, a CI workspace and a container build context.
RUN mkdir -p /srv

COPY testdata/ml-research/environment.yml /srv/ml-research/environment.yml
COPY testdata/bioinformatics/environment.yaml /srv/rnaseq-pipeline/environment.yaml
COPY testdata/webapp-build-context/environment.yml /srv/webapp/build-context/environment.yml
COPY testdata/unpinned/environment.yml /srv/unpinned-project/environment.yml

# App for putting the scalibr binary inside the container.
RUN mkdir -p /app
WORKDIR /app

# Default command: start bash so the container stays alive interactively.
CMD ["/bin/bash"]
