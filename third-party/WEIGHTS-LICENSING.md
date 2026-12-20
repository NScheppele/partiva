# Spleeter ONNX artifact provenance and weight-licensing evidence

Reviewed: 2026-12-20 UTC. This note is evidence preservation, not legal advice.

## Artifact chain

Partiva's `models-v1` GitHub release mirrors these four files byte-for-byte
from `Best-Practice/spleeter-4stems-onnx` revision
`486643021f18a4d057d282fff1d11b89a30e9887`:

| file | bytes | SHA-256 |
|---|---:|---|
| `vocals.fp16.onnx` | 19,714,141 | `db47148ab1c52709ce694893f532c91abfe3edc4d46238939570e036a22878ca` |
| `drums.fp16.onnx` | 19,714,140 | `7ae4002e5633634674f74dc3356d5875b0da894d59ce0f60e844bb8f9cb8aa92` |
| `bass.fp16.onnx` | 19,714,139 | `ba4c4949a27222492cca49859901a873b4b71461dc48c7c5a51f93d31eb11f55` |
| `other.fp16.onnx` | 19,714,140 | `3cc59116cb7195946ab9596d8ca25984d09c0f8a70db8cf85d063132f97bc61d` |

Total: 78,856,560 bytes.

The conversion source repository is
`madewith-bestpractice/spleeter-4stems-onnx`. Its README says it is Apache-2.0
because parts derive from sherpa-onnx, directs product distributors to its
NOTICE, and states that the model weights are Deezer's and MIT. The verbatim
upstream Apache license and NOTICE are preserved beside this file.

## Evidence supporting MIT-licensed weights

The strongest primary evidence is the peer-reviewed Journal of Open Source
Software paper by the Spleeter authors:

> Romain Hennequin, Anis Khlif, Felix Voituret, and Manuel Moussallam,
> “Spleeter: a fast and efficient music source separation tool with
> pre-trained models,” Journal of Open Source Software 5(50):2154 (2020),
> doi:10.21105/joss.02154.

The paper states:

> “Spleeter source code and pre-trained models are available on github and
> distributed under a MIT license.”

Deezer also publicly distributes the pretrained models, and the upstream
NOTICE reports that Deezer trained them on its own licensed catalogue rather
than MUSDB18. On that account, MUSDB18's non-commercial data terms are not
upstream of these weights. That provenance statement is relevant but is not a
separate license grant.

## Remaining ambiguity

The license section of `deezer/spleeter`'s README says only:

> “The code of Spleeter is MIT-licensed.”

It does not explicitly repeat “weights” or “pre-trained models” there. Open
Deezer issues [#898](https://github.com/deezer/spleeter/issues/898) and
[#959](https://github.com/deezer/spleeter/issues/959) ask for explicit
confirmation. In the evidence reviewed on 2026-12-20, neither had a maintainer
answer resolving the question.

## Practical position

The evidence favoring MIT-licensed weights is substantial, but commercial
redistribution should not be described as absolutely certain unless Deezer or
counsel resolves the residual ambiguity. Partiva therefore preserves the
Deezer MIT notice, the conversion project's Apache license and NOTICE, and
attribution to Deezer, sherpa-onnx/Xiaomi, and madewith-bestpractice rather
than relying on a simplified “MIT model” label alone.
