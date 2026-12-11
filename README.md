# Various documentation for reference

## EvalHub build and promotion flow

[Upstream PRs to ODH images and staged RHOAI
installers](EvalHub/pr-to-installer/pr-to-installer-build-flow.md) — separate service, operator,
SDK and contrib paths, build gates, source evidence and open handoff questions.

## EvalHub local testing

[Local kind testing environment plan](EvalHub/local-kind/local-kind-testing-plan.md) —
ARM64 Mac setup with mock and external OpenAI-compatible LLM modes.

[Local kind build and deployment scripts](EvalHub/local-kind/README.md) —
Podman image builds/loading, scoped deployment, smoke checks and cleanup.

## EvalHub cluster versions

[![evalhub-prabhu:prabhu-comhub](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fevalhub-prabhu.apps.rosa.prabhu-comhub.xqmp.p3.openshiftapps.com%2Fapi%2Fv1%2Fhealth&query=%24.build&label=evalhub-prabhu%3Aprabhu-comhub&color=007ACC)](https://evalhub-prabhu.apps.rosa.prabhu-comhub.xqmp.p3.openshiftapps.com/api/v1/health)

## MLFlow versions for rhoai releases

<!-- mlflow-badges:start -->
[![rhoai-3.4](https://img.shields.io/badge/rhoai--3.4-v3.10.1-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.4/config/component_metadata.yaml)
<br>
[![rhoai-3.5-ea.1](https://img.shields.io/badge/rhoai--3.5--ea.1-v3.12.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.5-ea.1/config/component_metadata.yaml)
[![rhoai-3.5-ea.2](https://img.shields.io/badge/rhoai--3.5--ea.2-v3.13.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.5-ea.2/config/component_metadata.yaml)
[![rhoai-3.5](https://img.shields.io/badge/rhoai--3.5-v3.14.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.5/config/component_metadata.yaml)
<br>
[![rhoai-3.6-ea.1](https://img.shields.io/badge/rhoai--3.6--ea.1-v3.14.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.6-ea.1/config/component_metadata.yaml)
[![rhoai-3.6-ea.2](https://img.shields.io/badge/rhoai--3.6--ea.2-v3.15.2-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.6-ea.2/config/component_metadata.yaml)
[![rhoai-3.6](https://img.shields.io/badge/rhoai--3.6-v3.17.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.6/config/component_metadata.yaml)
<br>
[![rhoai-3.7-ea.1](https://img.shields.io/badge/rhoai--3.7--ea.1-v3.17.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.7-ea.1/config/component_metadata.yaml)
[![rhoai-3.7](https://img.shields.io/badge/rhoai--3.7-v3.17.0-0194E2)](https://github.com/red-hat-data-services/mlflow-operator/blob/rhoai-3.7/config/component_metadata.yaml)
<!-- mlflow-badges:end -->
