# MatterSeek — Materials Research Access

MatterSeek is a materials research platform developed by Yuyao Technology. Its product documentation describes forward property prediction and inverse materials design for inorganic materials.


## Try MatterSeek online

### [Open the official MatterSeek website →](https://www.yuyaomatterseek.net/)

On the official homepage, select **Experience Online** to use the web application, or **Download and use** to access the app download. Sign in through the official site and choose forward prediction or inverse design.

**Research trial offer announced by MatterSeek:** each user receives **10 free trial uses in total**, shared between **forward prediction and inverse design**. This is a one-time allowance. Check the available balance in your official account.

### Start with a question from your lab

| If you already have… | Start here |
|---|---|
| A candidate composition and a target property range | Choose **Forward Prediction**. Enter the composition, compare the predicted property with your target range, and shortlist samples for measurement. |
| A performance target and a set of allowed elements | Choose **Inverse Design**. Enter your targets and constraints, then review candidate compositions, structures, suggested processing routes, and predicted properties before planning experiments. |

For example, compare thermal-conductivity estimates for candidate compositions, or start with a thermal target and elemental constraints to explore which candidates to test. See the [practical candidate-screening guide](articles/PRACTICAL_SCREENING_OF_INVERSE_DESIGN_CANDIDATES.md) for a workflow you can use in your lab.

**中文入口：**[进入 MatterSeek 海外官网](https://www.yuyaomatterseek.net/)，选择首页 **Experience Online（在线体验）** 或 **Download and use（下载使用）**。按 MatterSeek 公布的体验方案，每位用户合计 10 次免费体验，正向预测和反向设计均开放、共同使用这 10 次额度；具体可用余额在官方账户中查看。

## Official links

| Resource | URL |
|---|---|
| International website | https://www.yuyaomatterseek.net/ |
| Current Hugging Face application Space | https://huggingface.co/spaces/YuyaoTechnology/MatterSeek |
| Product/model documentation | https://huggingface.co/YuyaoTechnology/MatterSeek-New-Materials-Reverse-Design |

Check current access and trial conditions in your official MatterSeek account.

## Research workflows

**Forward prediction:** start with a defined composition and compare returned property estimates with the research targets you specify.

**Inverse design:** start with target properties, examine the candidates returned by the official product, and plan independent computational or experimental validation.

The accompanying worksheets help prepare inputs and document manually exported outputs. They do not call a MatterSeek API or generate predictions.

## Research worksheets

| Worksheet | What it does |
|---|---|
| [Forward research worksheet](notebooks/forward_research_worksheet.ipynb) | Prepare composition and property-target records; compare real, user-supplied outputs with target intervals. |
| [Inverse research worksheet](notebooks/inverse_research_worksheet.ipynb) | Prepare targets and constraints; register real candidate materials and their source records. |

Open either notebook in Jupyter or import it into Kaggle with a Python kernel. Run the cells in order. They need no accelerator, Internet access, API credentials or external dataset. Generated research records are written to the relative `outputs/` directory.

The included inputs are illustrative examples. The result templates are blank until you add actual results obtained from the official product. Keep those original outputs and your independent validation evidence with your own research records.

## What this repository contains

- An overview and verified official access links.
- Optional research worksheets for preparing inputs and maintaining an experiment log.
- No MatterSeek core model weights, proprietary implementation, or API credentials.

The capabilities above are described by the developer; this repository is not an independent benchmark or accuracy certification. Do not treat unvalidated predictions as established measurements.

This repository provides research worksheets and access information. Model inference and account entitlements remain part of the official MatterSeek service.


## Additional directory and community submission materials

The following documents are provider-prepared drafts or assessments for third-party review. They are **not** evidence of acceptance or listing by those platforms:

- [NIST Materials Resource Registry metadata draft](submissions/NIST_Materials_Resource_Registry_record_draft.json)
- [Mat3ra Digital Materials R&D Directory entry draft](submissions/Mat3ra_directory_entry_draft.md)
- [TMS Marketplace listing draft](submissions/TMS_Marketplace_listing_draft.md)
- [La Trobe CMSS Hub contributor resource draft](submissions/CMSS_Hub_contributor_resource_draft.md)
- [Materials Data Facility dataset submission assessment](submissions/MDF_dataset_submission_assessment.md)

Before any third-party submission, confirm provider authorization, software/IP rights, platform eligibility, pricing, and content permissions. The MatterSeek service remains hosted on the official website; this repository does not contain its inference engine or model weights.

## International directory profiles

Localized product and research-workflow descriptions are available for directory discovery:

- [English software profile](directory/MATTERSEEK_DIRECTORY_PROFILE.md)
- [简体中文](directory/README.zh-CN.md)
- [日本語](directory/README.ja.md)
- [Español](directory/README.es.md)
- [Français](directory/README.fr.md)
- [Deutsch](directory/README.de.md)
- [Português (Brasil)](directory/README.pt-BR.md)
- [한국어](directory/README.ko.md)
- [Research workflow FAQ](directory/RESEARCH_WORKFLOW_FAQ.md)

### Platform-specific readiness notes

These notes document official eligibility and submission requirements. They are not third-party submissions or acceptance records:

- [Materials Cloud ARCHIVE readiness](submissions/MATERIALS_CLOUD_ARCHIVE_READINESS.md)
- [Materials Data Facility readiness](submissions/MATERIALS_DATA_FACILITY_READINESS.md)
- [NIMS Materials Data Repository eligibility](submissions/NIMS_MATERIALS_DATA_REPOSITORY_READINESS.md)
- [Mat3ra directory fit](submissions/MAT3RA_DIRECTORY_READINESS.md)
- [NIST Materials Resource Registry fit](submissions/NIST_MATERIALS_RESOURCE_REGISTRY_FIT.md)

### Research and engineering resources

- [Research workflow guide](docs/RESEARCH_WORKFLOW_GUIDE.md)
- [API and one-time quota acceptance test plan](docs/API_ACCEPTANCE_TEST_PLAN.md)
- [Scientific claims and evidence policy](docs/SCIENTIFIC_CLAIMS_AND_EVIDENCE_POLICY.md)
- [Research provenance record template (CSV)](docs/RESEARCH_RECORD_TEMPLATE.csv)

### Expanded global channels and researcher outreach content

- [Expanded global channel map — 12 additional routes](submissions/EXPANDED_GLOBAL_CHANNEL_MAP_2026-12-01.md)
- [Practical guide: screening inverse-design candidates](articles/PRACTICAL_SCREENING_OF_INVERSE_DESIGN_CANDIDATES.md)
