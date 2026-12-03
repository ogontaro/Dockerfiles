FROM ubuntu:26.04

ARG TARGETARCH
ARG HELM_VERSION=v3.17.3
ARG HELMFILE_VERSION=0.171.0

# パイプ途中のコマンド(curlなど)の失敗を握りつぶさないようにする
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN apt-get update \
    && apt-get install -y \
    git \
    wget \
    curl \
    ca-certificates \
    gpg \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# TODO: helm-secretのバグ対応のために、一次対応
## https://github.com/helm/helm/issues/30876
RUN curl -fsSL "https://get.helm.sh/helm-${HELM_VERSION}-linux-${TARGETARCH}.tar.gz" \
    | tar -xz -C /tmp \
    && mv "/tmp/linux-${TARGETARCH}/helm" /usr/local/bin/helm \
    && chmod +x /usr/local/bin/helm \
    && rm -rf "/tmp/linux-${TARGETARCH}"

RUN curl -fsSL "https://github.com/helmfile/helmfile/releases/download/v${HELMFILE_VERSION}/helmfile_${HELMFILE_VERSION}_linux_${TARGETARCH}.tar.gz" \
    | tar -xz -C /tmp helmfile \
    && mv /tmp/helmfile /usr/local/bin/helmfile \
    && chmod +x /usr/local/bin/helmfile

WORKDIR /workspace

CMD ["tail", "-f", "/dev/null"]
