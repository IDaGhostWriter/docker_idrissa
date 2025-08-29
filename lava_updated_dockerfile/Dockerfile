# Use an official Perl image as base
FROM perl:5.36

# Install system dependencies
RUN apt-get update && \
    apt-get install -y \
    git \
    build-essential \
    cpanminus \
    wget \
    unzip \
    curl \
    gcc \
    g++ \
    make \
    && apt-get clean

# Install Perl modules required by LAVA
RUN cpanm --notest Bio::Perl Getopt::Long File::Spec List::Util

# Clone LAVA repository
RUN git clone https://github.com/pseudogene/lava-dna.git /opt/lava

# Install LAVA Perl modules system-wide
WORKDIR /opt/lava
RUN perl Makefile.PL && make && make test && make install

# Install Primer3 from source
WORKDIR /tmp
RUN git clone https://github.com/primer3-org/primer3.git && \
    cd primer3/src && \
    make && \
    make test && \
    cp primer3_core /usr/local/bin/ && \
    cd / && rm -rf /tmp/*

# Make lava.pl executable
RUN chmod +x /opt/lava/lava.pl

# Add LAVA to PATH
ENV PATH="/opt/lava:${PATH}"

# Create a wrapper script for convenience
RUN echo '#!/bin/bash\nperl /opt/lava/lava.pl "$@"' > /usr/local/bin/lava && \
    chmod +x /usr/local/bin/lava

# Default workdir (user can mount FASTA here)
WORKDIR /data

# Default command
CMD ["lava", "-h"]
