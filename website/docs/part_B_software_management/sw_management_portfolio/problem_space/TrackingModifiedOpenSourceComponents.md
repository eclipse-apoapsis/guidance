---
title: Tracking Modified Open Source Components
---

<!--
SPDX-FileCopyrightText: Copyright (C) 2026 Contributors to the Eclipse Foundation

These materials are made available under the
terms of the Creative Commons Attribution 4.0 International Public License which is available at
https://creativecommons.org/licenses/by/4.0/legalcode .

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
License for the specific language governing permissions and limitations
under the License.

SPDX-License-Identifier: CC-BY-4.0

AI Disclosure: This file was largely AI-generated, with AI assistance
in drafting and review. Technical references were checked against SPDX 2.3.

Assisted-by: OpenAI ChatGPT and Codex
-->

> As a compliance manager I want to be informed whether the used open source software components have been modified by the developer, so that the right license obligations can be attributed to this component in compliance with the respective OSS license.

— Community workshop, [issue #94](https://github.com/eclipse-apoapsis/guidance/issues/94).

**Refined for this page:** As a compliance manager, I want to know which open source components have been modified and which source was assessed, so that I can review the applicable license obligations.

A modified open source component is a third-party component whose source differs from the upstream release.

[SPDX 2.3 package information](https://github.com/spdx/spdx-spec/blob/v2.3/chapters/package-information.md) supports four aspects:

1. **Modification declaration.** SPDX 2.3 can carry this in `PackageSourceInfo` or `PackageComment`. [Annotations](https://github.com/spdx/spdx-spec/blob/v2.3/chapters/annotations.md) can record the annotator and date.
2. **Origin and lineage.** Describe the upstream package as a separate package element (`FilesAnalyzed` may be false). Each package has its own `PackageDownloadLocation`. `PackageOriginator` describes its originator; `PackageSupplier` identifies its supplier. Record a relationship only when supported by evidence.
3. **Source assessed.** `PackageDownloadLocation` records the package acquisition location, including a pinned VCS revision when available. Use assessment records to establish what was analyzed. `FilesAnalyzed` indicates whether file contents were available for or subjected to analysis. `PackageChecksum` and `PackageVerificationCode` identify the package and the analyzed file set, respectively, where applicable. None establishes a difference from upstream by itself.
4. **License review.** SPDX 2.3 distinguishes `PackageLicenseDeclared` from `PackageLicenseConcluded`; `PackageLicenseComments` can explain the conclusion.

Where lineage and ordering are established:

`SPDXRef-Modified DESCENDANT_OF SPDXRef-Upstream`

If the lineage is known but ordering is unclear, `VARIANT_OF` may apply. See [SPDX 2.3 relationships](https://github.com/spdx/spdx-spec/blob/v2.3/chapters/relationships-between-SPDX-elements.md).

A missing declaration does not establish that a component is unmodified. Neither a declaration nor a verification code establishes license obligations.

SPDX 3.x relationship models and CycloneDX are out of scope here.
