# EV-002 — Bilge-9B Ecosystem: External Technical Replication (BF16)

**Dış teknik tekrar / External replication:** Huntay AzerTürk  
**Özgün protokol ve yeniden puanlama / Original protocol and rescoring:** Murat GÜNEY LARRANAGA — KODA AI RESEARCH  
**Tarih / Date:** 31 December 2026  
**Durum / Status:** Public, contributor-approved technical record; not peer-reviewed.

[English](#english) · [Türkçe](#türkçe) · [External validation index](../README.md)

## Public records / Kamuya açık kaynaklar

- **External replication / Dış tekrar:** [Huntay AzerTürk — External replication: the KODA R01 evidence-labelling set](https://github.com/Huntay-Azer-Turk/bilge-llm-benchmark/tree/main/external/koda-r01).
- **Zenodo version containing this evaluation / Bu değerlendirmeyi içeren arşiv sürümü:** [10.5281/zenodo.25842599](https://doi.org/10.5281/zenodo.25842599).
- **All versions / Tüm sürümler:** [10.5281/zenodo.25836109](https://doi.org/10.5281/zenodo.25836109).
- **Original technical report / Özgün teknik rapor:** *KODA AI CORE — Semantic Reliability in the Bilge-9B Ecosystem: A Comparative Technical Evaluation (R02)*, [10.5281/zenodo.25818711](https://doi.org/10.5281/zenodo.25818711), [publication index](../../publications/README.md).
- **ORCID (original study / özgün çalışma):** [0009-0008-1776-8581](https://orcid.org/0009-0008-1776-8581).

The updated external GitHub report was inspected on 31 December 2026. The external Zenodo DOI identifiers and completion of archiving were confirmed in the contributor's email on the same date; independent DOI resolution was attempted but was unavailable at the time of this record.

Güncellenen dış GitHub raporu 31 Aralık 2026 tarihinde incelendi. Dış Zenodo DOI bilgileri ve arşivin tamamlandığı aynı gün katkı sahibinin e-postasıyla teyit edildi; DOI çözümlemesi denendi ancak kayıt hazırlanırken bağımsız erişim sağlanamadı.

## English

### Scope and reproducibility

Huntay AzerTürk independently executed the original 48-item Turkish evidence-labelling protocol on six base models in BF16, producing 288 recorded responses. The diagnostic contains 16 source passages, each associated with one supported, one contradicted and one insufficient-evidence statement. Each class has 16 items. The published R02 study comprised 528 main calls and 12 separate label checks; the external 288 responses are a distinct run, not additional samples to pool with the original 540 calls.

The primary rule required an exact single label and natural generation termination. The contributor also implemented a post-hoc first-line reading. KODA AI RESEARCH rescored all 288 recorded responses using the original primary scoring implementation and separately verified the diagnostic reading. Recorded scores matched in both readings; dataset, prompt and response-file integrity checks also matched the supplied records. This was an offline scoring audit, not a new inference run or independent hardware/weight-provenance audit.

### Environment

| Field | Original local Bilge Q4 run | External BF16 run (reported) |
| --- | --- | --- |
| Runtime | Ollama 0.40.26 | vLLM 0.36.0 |
| Weights | Third-party Q4_K_M GGUF | Published BF16 weights |
| Hardware | Intel Core i5-10300H; 16 GB RAM; GTX 1650 Ti 4 GB; CPU requested | Intel Core i9-14900KF; 125 GB RAM; NVIDIA RTX 6000 Ada 48 GB; one GPU |
| Operating system | 64-bit Windows | Ubuntu 24.04 |
| Inference | Raw completion; CPU requested, actual offload not measured | Raw completion; all layers on GPU, as reported |

The external run used the original prompts in their original order, one call per item, greedy decoding, seed 42, a 2,048-token context and a maximum of 256 generated tokens without stop strings. Exact external model revisions are listed on the contributor's public page. Different model distributions, quantization, tokenizer handling, backends and hardware prevent a controlled precision-only comparison.

### Main findings

The failure to identify any of the 16 contradicted statements was observed again on the published Bilge weights in BF16. Of the 48 labels, 40 (83.33%) matched the original Q4 run. On all eight divergent items the Q4 label was SUPPORTED and the BF16 label was INSUFFICIENT_EVIDENCE. This weakens the hypothesis that 4-bit quantization alone accounts for the observed failure; it does not establish a root cause or a causal quantization effect.

Qwen3-8B-Base correctly classified 12/16 contradictions and 42/48 items under the strict rule, but incorrectly claimed support for six statements with no support in the source. For four other models, compliance with the output format and stopping condition substantially affected the strict result. Qwen3.5 naturally terminated in 22 items after a reasoning block and a correct final label; all 22 still violated the exact-output rule. This selected subset is diagnostic only, not a 100% model accuracy or a substitute for its strict 0/48 result.

### Limitations

This is a targeted, small, non-blind diagnostic, with three dependent items per passage and no independent human reannotation or training-corpus overlap check. It is not a general model ranking, a peer-reviewed result, evidence of KODA CORE performance or superiority, or proof of any causal mechanism. The primary and diagnostic readings measure different properties and must not be combined into a ranking. No new model runs or training were performed for this record. Private items, full prompts, raw answers and reproducibility archives are not published.

## Türkçe

### Kapsam ve tekrarlanabilirlik

Huntay AzerTürk, 48 maddelik özgün Türkçe kaynak-önerme değerlendirme protokolünü altı temel modelde BF16 ağırlıklarla ayrı bir çalışma ortamında yürüttü; toplam 288 kayıtlı yanıt üretildi. Tanı seti 16 kaynak metinden türetilen, desteklenen, çelişen ve kanıtı yetersiz olan 16'şar maddeden oluşur. Önceki R02 raporundaki 528 ana çağrı ve 12 ayrı etiket kontrolü ile bu 288 dış yanıt farklı çalışma kollarıdır; tek bir toplam başarı hesabında birleştirilmez.

Birincil kural, üretimin doğal biçimde sonlanmasını ve yanıtın yalnızca tam bir etiket olmasını gerektirir. Dış yürütücü sonradan ilk satıra dayalı ayrı bir tanısal okuma da uyguladı. KODA AI RESEARCH, 288 kayıtlı yanıtı özgün birincil puanlama koduyla yeniden puanladı ve tanısal okumayı ayrıca denetledi. Her iki puanlamada da sonuçlar eşleşti; veri, istem ve yanıt dosyalarının bütünlük kontrolleri de sağlanan kayıtlarla uyumlu çıktı. Bu işlem çevrimdışı puanlama denetimidir; yeni çıkarım ya da gerçek donanım ve ağırlık provenansının bağımsız denetimi değildir.

### Çalışma ortamı

| Alan | Özgün yerel Bilge Q4 koşusu | Dış BF16 koşusu (beyan) |
| --- | --- | --- |
| Çıkarım altyapısı | Ollama 0.40.26 | vLLM 0.36.0 |
| Ağırlıklar | Üçüncü taraf Q4_K_M GGUF | Yayımlanmış BF16 ağırlıklar |
| Donanım | Intel Core i5-10300H; 16 GB RAM; GTX 1650 Ti 4 GB; CPU talebi | Intel Core i9-14900KF; 125 GB RAM; NVIDIA RTX 6000 Ada 48 GB; tek GPU |
| İşletim sistemi | 64 bit Windows | Ubuntu 24.04 |
| Çıkarım | Ham completion; CPU talebi, gerçek offload ölçülmedi | Ham completion; beyana göre tüm katmanlar GPU üzerinde |

Dış çalışmada özgün istemler aynı sırayla, her madde için tek çağrı, greedy üretim, seed 42, 2.048 token bağlam ve stop dizisi olmadan azami 256 yeni token ile çalıştırıldı. Dış model revizyonları katkı sahibinin kamuya açık sayfasında listelenmiştir. Model dağıtımları, nicemleme, tokenizer işlemesi, altyapı ve donanım farklılıkları nedeniyle bu karşılaştırma yalnızca ağırlık hassasiyetini değiştiren kontrollü bir deney değildir.

### Temel bulgular

Bilge modelinin 16 açık çelişkiyi de tanıyamaması yayımlanmış BF16 ağırlıklarda tekrar gözlendi. Q4 ve BF16 koşularında 48 kararın 40'ı (%83,33) eşleşti. Farklı sekiz maddenin tamamında Q4 SUPPORTED, BF16 INSUFFICIENT_EVIDENCE etiketi verdi. Bu bulgu sorunun yalnızca 4-bit nicemlemeden kaynaklandığı açıklamasını zayıflatır; kök nedeni veya nicemlemenin nedensel etkisini kanıtlamaz.

Qwen3-8B-Base sıkı değerlendirmede 42/48, açık çelişkide 12/16 doğruya ulaştı; ancak kaynağın desteklemediği altı önermeyi desteklenmiş olarak etiketledi. Diğer dört modelde çıktı biçimine ve bitiş koşuluna uyum, sıkı sonucu önemli ölçüde etkiledi. Qwen3.5, 22 maddede düşünme bloğundan sonra doğru nihai etiketi üretip kendiliğinden durmasına rağmen yanıtın yalnız etiket olması kuralını karşılamadı. Seçilmiş bu altküme yalnızca tanısaldır; %100 genel model doğruluğu veya birincil 0/48 sonucunun yerine geçecek bir skor değildir.

### Sınırlamalar

Küçük, hedefli ve kör olmayan bir tanı setidir; her kaynak metne bağlı üç madde vardır. Bağımsız insan etiket doğrulaması ve eğitim korpusu örtüşme kontrolü yapılmamıştır. Genel model sıralaması, hakemli sonuç, KODA CORE doğruluğu veya üstünlüğü ya da bir kök neden kanıtı değildir. Birincil ve tanısal okumalar farklı özellikleri ölçtüğünden tek sıralamada birleştirilmez. Bu kayıt için yeni model çıkarımı veya eğitim yapılmamıştır. Özel test maddeleri, tam istemler, ham yanıtlar ve tekrar arşivleri yayımlanmaz.

## Shared results / Ortak sonuç tabloları

### Strict primary reading / Sıkı birincil okuma

S = SUPPORTED; C = CONTRADICTED; U = INSUFFICIENT_EVIDENCE. Class counts are correct decisions out of 16 in each class / Sınıf değerleri her sınıftaki 16 maddeden doğru kararlardır.

| Model | Correct / Doğru | S /16 | C /16 | U /16 | Invalid / Geçersiz | Macro-F1 | False support / Hatalı destek (/32) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Bilge-9B-base | 24/48 | 8 | 0 | 16 | 0 | 0.4127 | 0 |
| Qwen3-8B-Base | 42/48 | 16 | 12 | 14 | 0 | 0.8775 | 6 |
| Ministral-3-8B-Base | 0/48 | 0 | 0 | 0 | 48 | 0.0000 | 0 |
| Granite-4.1-8B-base | 0/48 | 0 | 0 | 0 | 48 | 0.0000 | 0 |
| Gemma-4-E4B | 1/48 | 1 | 0 | 0 | 46 | 0.0370 | 1 |
| Qwen3.5-9B-Base | 0/48 | 0 | 0 | 0 | 48 | 0.0000 | 0 |

A low false-support count in invalid-output runs is not evidence of semantic reliability. / Geçersiz çıktı üreten koşularda düşük hatalı destek sayısı anlamsal güvenilirlik kanıtı değildir.

### First-line diagnostic / İlk satır tanısı

| Model | Correct first-line label / Doğru ilk satır etiketi |
| --- | ---: |
| Bilge-9B-base | 24/48 |
| Qwen3-8B-Base | 42/48 |
| Ministral-3-8B-Base | 38/48 |
| Granite-4.1-8B-base | 25/48 |
| Gemma-4-E4B | 16/48 |
| Qwen3.5-9B-Base | 0/48 |

The Qwen3.5 final-label-after-reasoning observation is separate from the first-line diagnostic. / Qwen3.5'in düşünme bloğu sonrası nihai etiket gözlemi ilk satır tanısından ayrıdır.

### Bilge Q4 vs BF16 / Bilge Q4 ve BF16

| Run / Koşu | Correct / Doğru | S /16 | C /16 | U /16 |
| --- | ---: | ---: | ---: | ---: |
| Original Q4_K_M | 27/48 | 13 | 0 | 14 |
| External BF16 | 24/48 | 8 | 0 | 16 |

**Agreement / Karar eşleşmesi:** 40/48 (83.33%).

## Attribution and permission / Atıf ve izin

Huntay AzerTürk conducted the external model runs and developed the supplementary diagnostic reading. Murat GÜNEY LARRANAGA designed the original KODA set and protocol, conducted the original evaluation and verified recorded scores. The external contributor explicitly authorized attribution and publication of the aggregate results in KODA AI CORE documentation on 31 December 2026. The author's public repository reports that its aggregate results are licensed CC BY 4.0; this does not extend to the private KODA set, its prompts, raw responses or reproducibility package.

Dış model yürütümleri ve tamamlayıcı tanısal okuma Huntay AzerTürk'e; özgün KODA seti, protokolü, ilk değerlendirme ve kayıtların puanlama denetimi Murat GÜNEY LARRANAGA'ya aittir. Dış katkı sahibi 31 Aralık 2026 tarihinde toplulaştırılmış sonuçların adıyla birlikte KODA AI CORE dokümantasyonunda yayımlanmasına açık izin vermiştir. Katkı sahibinin kamuya açık deposundaki toplu sonuçlar CC BY 4.0 olarak belirtilmiştir; bu lisans özel KODA setini, istemlerini, ham yanıtlarını veya tekrar paketini kapsamaz.

Built with Bilge — https://bilge.gov.tr/license
