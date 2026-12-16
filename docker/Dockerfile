FROM anaconda/miniconda:26.3.2@sha256:ffb09b25d6ba331b18f0a87f5b2f0fc1b6e661f99f765e4c2d7f61e015df0efd as base

COPY environment.yml ./
RUN conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main && \
    conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r && \
    conda env update -f environment.yml -n base && \
    conda clean -af


FROM base as dependencies

ENV PATH="/opt/miniconda3/bin:$PATH"
WORKDIR /opt/stactools-panama-copc
COPY --from=base /opt/miniconda3 /opt/miniconda3
COPY pyproject.toml ./
COPY src/stactools/panama_copc/__init__.py src/stactools/panama_copc/
RUN apt-get -y -q update \
    && apt-get -y -q install build-essential git \
    && rm -rf /var/lib/apt/lists/
RUN pip install .
RUN python -c "import shutil, site, pathlib; [shutil.rmtree(path) for root in site.getsitepackages() for path in pathlib.Path(root).glob('stactools/panama_copc')]"


FROM dependencies as builder

ENV PATH="/opt/miniconda3/bin:$PATH"
WORKDIR /opt/stactools-panama-copc
COPY --from=base /opt/miniconda3 /opt/miniconda3
COPY pyproject.toml ./
COPY src ./src
RUN pip install -U pip \
    && pip install .
WORKDIR /
RUN rm -rf /opt/stactools-panama-copc
CMD [ "stac", "panamacopc" ]


FROM dependencies as dev-dependencies

ENV PATH="/opt/miniconda3/bin:$PATH"
WORKDIR /opt/stactools-panama-copc
COPY --from=base /opt/miniconda3 /opt/miniconda3
COPY pyproject.toml .
RUN pip install -e '.[dev]' \
    && git init


FROM dev-dependencies as dev-builder

ENV PATH="/opt/miniconda3/bin:$PATH"
WORKDIR /opt/stactools-panama-copc
COPY --from=base /opt/miniconda3 /opt/miniconda3
COPY . .
CMD [ "stac", "panamacopc" ]
