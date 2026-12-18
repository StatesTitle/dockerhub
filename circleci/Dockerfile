FROM cimg/python:3.14.11

### 1. Underwriter build headers, Thrift compiler, and FreeTDS / unixODBC (pyodbc)
RUN sudo apt-get update -y \
    && sudo apt-get install -y --no-install-recommends \
        libffi-dev \
        libssl-dev \
        thrift-compiler \
        unixodbc-dev \
        unixodbc \
        tdsodbc \
        freetds-dev \
        freetds-bin \
        g++ \
    && printf '[FreeTDS]\nDescription=FreeTDS Driver\nDriver=/usr/lib/x86_64-linux-gnu/odbc/libtdsodbc.so\nSetup=/usr/lib/x86_64-linux-gnu/odbc/libtdsS.so\n' \
        | sudo tee -a /etc/odbcinst.ini > /dev/null \
    && sudo rm -rf /var/lib/apt/lists/*

ENV ODBCSYSINI=/etc/

### 2. Azure CLI
# https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt
RUN curl -sL https://azurecliprod.blob.core.windows.net/\$root/deb_install.sh | sudo bash \
    && sudo rm -rf /var/lib/apt/lists/*

### 3. GitHub CLI
# https://github.com/cli/cli/blob/trunk/docs/install_linux.md
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
    && sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" \
        | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
    && sudo apt-get update -y \
    && sudo apt-get install -y --no-install-recommends gh \
    && sudo rm -rf /var/lib/apt/lists/*
