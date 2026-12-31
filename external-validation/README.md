# External Validation / Dış Teknik Doğrulama

[English](#english) · [Türkçe](#türkçe) · [Research home](../README.md)

## English

This section documents external technical replication and follow-up evaluations related to KODA AI RESEARCH. Each record will identify the evaluation scope, contributor attribution (with approval), model version, execution environment, scoring protocol, findings, and limitations.

### Record index

EV-001 and EV-002 are published as contributor-approved external technical replication records. EV-001 is a model-developer-led replication; neither record constitutes independent validation of KODA CORE.

| Record | Scope | Publication status |
| --- | --- | --- |
| [EV-001](001_KERVAN_MESUT_FELAT_OZSOY/README.md) | Kervan 9B — semantic-role consistency, external technical replication (Mesut Felat Özsoy, [ORCID](https://orcid.org/0009-0004-7974-0999)) | R02 published on GitHub, 1 Jan 2027 · final contributor approval; consolidated report/DOI requires separate review |
| [EV-002](002_BILGE_HUNTAY_AZERTURK/README.md) | Bilge 9B ecosystem — semantic reliability evaluation (Huntay AzerTürk) | Published · [External GitHub report](https://github.com/Huntay-Azer-Turk/bilge-llm-benchmark/tree/main/external/koda-r01) · [Version DOI](https://doi.org/10.5281/zenodo.25842599) (contributor-confirmed; see record for verification status) |

### Evidence and release policy

- Separate original evaluations, external reruns, supplementary diagnostic datasets, and rescoring of existing responses.
- Distinguish exact response agreement from accuracy and file integrity from scientific validity.
- Report model versions, quantization, hardware, runtime, prompts and scoring conditions insofar as authorized and available; document missing or non-equivalent conditions.
- Do not treat model-developer feedback or an external technical rerun as peer review or as independent validation of KODA CORE itself.
- Release only approved summaries and artifacts. Private test items, prompts, raw responses, and private packages remain excluded unless separately authorized.
- Preserve unfavorable findings, attribution, limitations, and the original report record. Link a public source or persistent identifier only after it is available and verified.

See the [reproducibility protocol](../REPRODUCIBILITY.md), [evidence policy](../research/README.md), and [publications](../publications/README.md).

## Türkçe

Bu bölüm, KODA AI RESEARCH ile ilişkili dış teknik tekrarları ve tamamlayıcı değerlendirmeleri kayıt altına almak için oluşturulmuştur. Her kayıtta değerlendirme kapsamı, onaylı katkı atfı, model sürümü, çalışma ortamı, puanlama protokolü, bulgular ve sınırlamalar yer alacaktır.

### Kayıt dizini

EV-001 ve EV-002, katkı sahiplerinin onayladığı dış teknik tekrar kayıtları olarak yayımlandı. EV-001 model geliştiricisinin yürüttüğü teknik tekrardır; iki kayıt da KODA CORE'un bağımsız doğrulaması değildir.

| Kayıt | Kapsam | Yayın durumu |
| --- | --- | --- |
| [EV-001](001_KERVAN_MESUT_FELAT_OZSOY/README.md) | Kervan 9B — semantik rol tutarlılığı, dış teknik tekrar (Mesut Felat Özsoy, [ORCID](https://orcid.org/0009-0004-7974-0999)) | R02 GitHub'da yayımlandı, 1 Ocak 2027 · nihai katkı sahibi onayı; birleşik rapor/DOI için ayrı inceleme gerekli |
| [EV-002](002_BILGE_HUNTAY_AZERTURK/README.md) | Bilge 9B ekosistemi — anlamsal güvenilirlik değerlendirmesi (Huntay AzerTürk) | Yayımlandı · [Dış GitHub raporu](https://github.com/Huntay-Azer-Turk/bilge-llm-benchmark/tree/main/external/koda-r01) · [Sürüm DOI](https://doi.org/10.5281/zenodo.25842599) (katkı sahibi teyidi; erişim durumu ilgili kayıtta) |

### Kanıt ve yayın ilkeleri

- İlk değerlendirmeler, dış tekrarlar, tamamlayıcı tanısal veri setleri ve mevcut yanıtların yeniden puanlanması ayrı raporlanır.
- Birebir yanıt eşleşmesi doğruluktan, dosya bütünlüğü bilimsel geçerlilikten ayrı değerlendirilir.
- Yetkilendirilmiş ve mevcut olduğu ölçüde model sürümleri, nicemleme, donanım, çalışma ortamı, istemler ve puanlama koşulları belirtilir; eksik veya eşdeğer olmayan koşullar açıklanır.
- Model geliştiricisinin geri bildirimi veya dış teknik tekrar, hakem değerlendirmesi ya da KODA CORE'un bağımsız doğrulaması olarak sunulmaz.
- Yalnızca onaylanmış özetler ve belgeler yayımlanır. Özel test maddeleri, istemler, ham yanıtlar ve özel paketler ayrıca izin verilmedikçe paylaşılmaz.
- Olumsuz bulgular, atıflar, sınırlamalar ve özgün rapor kayıtları korunur. Kamuya açık kaynaklar ve kalıcı tanımlayıcılar erişilebilir ve doğrulanmış olduklarında eklenir.

[Tekrarlanabilirlik protokolü](../REPRODUCIBILITY.md) · [Kanıt politikası](../research/README.md) · [Yayınlar](../publications/README.md)
