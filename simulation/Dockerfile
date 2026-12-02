#
# A Docker image for running neuronal network simulations
#

FROM neuralensemble/base
LABEL org.opencontainers.image.authors="andrew.davison@unic.cnrs-gif.fr,p.gleeson@gmail.com"
LABEL org.opencontainers.image.description="A Docker image for running neuronal network simulations"


#### Set versions

ENV NEST_VER=3.10
ENV NRN_VER=9.0.2
ENV BRIAN2_VER=2.10.1
ENV PYNN_VER=0.14.0

RUN $VENV/bin/pip install scipy tables pythran pandas numexpr matplotlib --upgrade 

#### Install NEST

RUN $VENV/bin/pip install nest-simulator==$NEST_VER


#### Install NEURON

RUN $VENV/bin/pip install neuron==$NRN_VER


#### Install Brian2

RUN $VENV/bin/pip install brian2==$BRIAN2_VER


#### Set paths

ENV PATH=$PATH:$VENV/bin


#### Install PyNN

#########RUN $VENV/bin/pip install PyNN==$PYNN_VER
RUN $VENV/bin/pip install git+https://github.com/pgleeson/PyNN # temp install pynn 0.14 for neuroml

RUN cd /home/docker/env/neurosci/lib/python3.12/site-packages/pyNN/neuron/nmodl; nrnivmodl; cd -


#### Activate Python environment

WORKDIR /home/docker/

RUN echo "source $VENV/bin/activate" >> .bashrc
