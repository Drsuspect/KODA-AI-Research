# KODA AI RESEARCH — External Technical Replication 001
## Kervan 9B: dış teknik tekrar ve semantik rol tutarlılığı / External technical replication and semantic-role consistency

**Durum / Status:** R02 — nihai onaylı GitHub yayını / final contributor-approved GitHub release  
**İnceleme tarihi / Review date:** 31 Aralık / December 2026  
**Yayın tarihi / Publication date:** 1 Ocak / January 2027  
**Hazırlayan / Prepared by:** Murat GÜNEY LARRANAGA, KODA AI RESEARCH  
**Dış teknik katkı / External technical contribution:** Mesut Felat Özsoy ([ORCID: 0009-0004-7974-0999](https://orcid.org/0009-0004-7974-0999)), Kervan geliştiricisi / Kervan developer  
**Yayın koşulu / Publication condition:** Mesut Felat Özsoy, R02'yi her iki dilde incelemiş ve 1 Ocak 2027 tarihinde, üçüncü bölümdeki düşünme modu cümlesinin önerdiği biçimde iki dilde düzeltilmesi koşuluyla 4. bölümdeki toplu sonuçlar dahil bu dokümanın GitHub yayınına nihai onayını vermiştir. İstenen düzeltme uygulanmıştır. Onay yalnızca bu dokümanın GitHub yayını için geçerlidir; birleşik teknik rapor ve DOI alınacak yayın için ayrı ön inceleme ve onay gereklidir. / Mesut Felat Özsoy reviewed R02 in both languages and on 1 January 2027 granted final approval for GitHub publication of this document, including the aggregate results in Section 4, subject to the requested bilingual correction of the thinking-mode sentence in Section 3. The requested correction has been made. Approval is limited to the GitHub publication of this document; a consolidated technical report and DOI-bearing publication require separate prior review and approval.

---

## Türkçe

### 1. Amaç ve kapsam

KODA AI RESEARCH tarafından 28 Aralık 2026 tarihinde belgelenen Kervan 9B Türkçe semantik ve mantıksal çıkarım değerlendirmesinin seçilmiş bulguları, modelin geliştiricisi Mesut Felat Özsoy tarafından ayrı bir bilgisayarda tekrar sınanmıştır. Bu çalışma, dış teknik tekrar ve hedefli tanılama niteliğindedir. Geliştirici tarafından yürütülen tekrar, KODA AI RESEARCH'ten bağımsız bir yürütümdür; model geliştiricisinden bağımsız üçüncü taraf denetimi veya hakem değerlendirmesi değildir.

İki ayrı kanıt kolu bulunmaktadır: önceki istemlerin aynı model sürümüyle yeniden yürütülmesi ve geliştiricinin daha sonra hazırladığı yeni önvarsayım kontrol seti. Bu kollar tek bir başarı oranı altında birleştirilmez.

### 2. İlk değerlendirmenin deney ortamı ve tekrar

| Alan | KODA AI RESEARCH R01 |
|---|---|
| Model | Kervan Bilge 9B Instruct, `mfelat/kervan:q4_k_m` |
| Mimari / boyut | qwen3 / 9,03 milyar parametre |
| Model biçimi | GGUF, Q4_K_M |
| Yerel model kimliği | `9cdff345485f` |
| Model blob SHA-256 | `d0b49eef8813f1425802e4b610c2c3ee50c850ab7f946392c3fe9681b1b0311a` |
| Çıkarım altyapısı | Ollama 0.40.26, yerel `/api/generate` |
| Yerel donanım | Intel Core i5-10300H, 16 GB RAM, NVIDIA GeForce GTX 1650 Ti (4 GB VRAM), Windows 64-bit |
| İstek ayarları | Geri kazanılan isteklerde CPU (`num_gpu=0`); baskın ayarlar `num_ctx=2048`, `temperature=0`, `think=false`; `num_predict` ve diğer alanlar istek bazında değişmiştir. Erken istemlerde seed alanı gönderilmemiştir. |

Mesut Felat Özsoy, aynı Q4_K_M model dosyası ve Ollama 0.40.26 ile 83 isteği kendi bilgisayarında CPU üzerinde tekrar yürüttüğünü bildirmiştir. Bu bilgisayarı aşağıdaki Q8_0 ve BF16 değerlendirmelerinde de kullanmıştır; donanımın kesin işlemci/GPU modeli ve RAM kapasitesi bu kayıtla belirlenmemiştir. Tekrar paketindeki istemler tarihsel kaynak kodundan geri kazanılmış nesnelerdir; tarihsel HTTP trafiğinin bayt düzeyinde kaydı değildir. Diğer 47 tarihsel kaydın tam API gövdesi geri kazanılmadığı için 83 istekle aynı tekrar kapsamına dahil edilmez.

| Tekrar kontrolü | Sonuç |
|---|---:|
| Tekrar paketinde SHA-256 ile eşleşen dosya | 34/34 |
| Daha önce yeniden yürütülen isteklerle birebir eşleşen paket isteği | 83/83 |
| Tarihsel yanıtla birebir metin eşleşmesi — LF, ilk CPU koşusu | 55/83 (%66,27) |
| Tarihsel yanıtla birebir metin eşleşmesi — LF, ikinci CPU koşusu | 53/83 (%63,86) |
| Tarihsel yanıtla birebir metin eşleşmesi — özgün CRLF, CPU | 32/83 (%38,55) |
| İki LF koşusunun kendi aralarındaki birebir yanıt eşleşmesi | 58/83 (%69,88) |

İlk 55/83 sonucu, istem satır sonlarının CRLF'den LF'ye dönüştürüldüğü CPU koşusuna aittir. Özsoy 31 Aralık 2026 tarihinde CPU'daki yeniden denemede istekleri sekizerli gruplar hâlinde eşzamanlı gönderdiğini; özgün CRLF ve LF koşullarında yukarıdaki sonuçları aldığını bildirmiştir. İki LF koşusu da birbirinin aynısı değildir. **Bu oranlar birebir yanıt metni eşleşmesidir, doğruluk oranı değildir.** 83/83 paket isteği eşleşmesi, çalıştırmada CRLF→LF değişikliği yapılmadığı anlamına gelmez. Satır sonu ve koşudan koşuya değişkenlik gözlenmiştir; eşzamanlılık veya satır sonunun tek başına nedensel etkisi izole edilmemiştir. Rol ve kaynak sınırı hataları her koşuda sürmüştür. Tam istemi bulunmayan TEST 11'in kısmi yeniden yürütümü tam tekrar kanıtı olarak sunulmamaktadır.

### 3. Tekrar gözlemleri

- **Türkçe semantik rol çözümlemesi:** Etkilenenin başta geldiği etken ve edilgen cümlelerde eyleyen/etkilenen rollerinin karıştırılması yeniden gözlenmiştir. Hata tüm edilgen yapılara genellenemez: TEST 07'de eyleyenin başta olduğu P02 ve P04 her iki kayıtta da doğrudur.
- **Kaynak sınırı:** İki soruda (TEST 16 G05 ve TEST 16B A02), bir durumun tespit edilmemesinin onun yokluğu anlamına geldiği biçimindeki hatalı çıkarım dış yürütümde de görülmüştür.
- **Hassasiyet:** Özsoy, Q8 ve sıkıştırılmamış BF16 sürümlerinde llama.cpp ile rol karışıklığının sürdüğünü bildirmiştir. Bu gözlem, sorunun yalnızca Q4 nicemlemesine bağlanmasını desteklemez; model dağıtımı ve çalışma koşulları farklı olduğundan kök neden kanıtlanmış değildir.
- **Düşünme modu:** Gözlenen rol sorununu gidermemiştir. Buna karşılık TEST 02, 03 ve 04'teki 22 çıkarım sorusunda, Ollama'da LF satır sonlarıyla doğru sayısı düşünme modu kapalıyken 11/22, açıkken (daha yüksek yanıt sınırıyla) sıcaklığa göre 14–17/22 olmuştur. Bu farklı görevdeki fayda rol çözümlemesine genellenemez.

### 4. Geliştiricinin ek tanısal değerlendirmesi (Q8_0)

Özsoy, rol karışıklığını gözlemledikten sonra kurallı kalıplarla oluşturduğu, etkilenen kişinin başta geldiği 136 yeni kaynak cümleyi dört soru koşulunda değerlendirmiştir. Toplam 544 kayıtlı yanıtın yer aldığı özel değerlendirme arşivi KODA AI RESEARCH tarafından 30 Aralık 2026 tarihli teknik geri bildirimde bildirildiği üzere bütünlük ve ayrı puanlama koduyla denetlenmiş, kayıtlı puanlar yeniden elde edilmiştir. Bu işlem yeni model çıkarımı değil, mevcut yanıtlar üzerinden puanlama doğrulamasıdır.

**136 cümlelik ayrı deneyin koşulları — geliştiricinin 31 Aralık 2026 tarihli teyidi:**

| Alan | Dış ek deney |
|---|---|
| Model | Kervan-Bilge-9B-Instruct |
| Model biçimi / nicemleme | GGUF / Q8_0 (83 isteğin Q4_K_M koşusundan farklı) |
| Model dosyası SHA-256 (beyan) | `b4302ff42e62d05b24483ee09a50af6bd05c41c74f3aeadc76415f4f86045659` |
| Çıkarım altyapısı | llama.cpp b13368, GPU |
| Üretim | Sıcaklık 0; düşünme kapalı; en çok 48 yeni token |
| Şablon / sistem | GGUF şablonundaki varsayılan kimlik mesajı |
| Tekrar sayısı | Her istem bir kez çalıştırıldı |

Q8_0 dosyasının SHA-256 değeri geliştirici tarafından teyit edilmiştir; KODA AI RESEARCH tarafından model dosyası indirilerek bağımsız doğrulanmış değildir. Tam donanım modeli belirtilmemiştir.

| Soru koşulu | Doğru rol eşleştirmesi | Oran |
|---|---:|---:|
| Genel soru | 55/136 | %40,44 |
| Doğru önvarsayım: etkilenen soruda verili | 136/136 | %100,00 |
| Doğru önvarsayım: eyleyen soruda verili | 70/136 | %51,47 |
| Yanlış rol önvarsayımı | 9/136 | %6,62 |

KODA AI RESEARCH'in kayıtlar üzerinden hesapladığı özet ve Özsoy'un 31 Aralık 2026 tarihli tamamlayıcı hesabı:

| Tutarlılık ölçümü | Sonuç |
|---|---:|
| Dört soru koşulunun tamamında doğru rol eşleştirmesi (yanlış önvarsayım dahil) | 7/136 (%5,15) |
| Yanlış önvarsayım koşulu dışarıda bırakıldığında üç koşulun tamamında doğru rol eşleştirmesi (32 etken, 9 edilgen) | 41/136 (%30,15) |
| Her iki rol yönü ve her iki cümle yapısında tüm koşullarda başarılı kişi çifti | 0/34 |
| Yanlış önvarsayım dışarıda bırakıldığında başarılı kişi çifti | 0/34 |

7/136 ölçümü doğal bir soru-cevap çifti oluşturmayan yanlış önvarsayım koşulunu da içerir; bu nedenle üç koşullu 41/136 sonucu yanında raporlanır, birbirinin yerine kullanılmaz. Eyleyenin soruda doğru verildiği koşulda etken yapılar 54/68 (%79,41), edilgen yapılar 16/68 (%23,53) doğru sonuç vermiştir.

Bu belirli sette doğru etkilenenin soruda belirtilmesiyle rol eşleştirmesinin iyileşmesi, yanlış önvarsayımda ise belirgin biçimde bozulması, sorunun sağladığı rol bilgisinin metinden yapılan çözümlemeyi etkileyebileceğini düşündürmektedir. Gözlem tek başına modelin iç işlem mekanizmasını veya genel Türkçe anlama düzeyini kanıtlamaz.

### 5. Sınırlamalar, etik ve sonuç

- İlk değerlendirme küçük, keşif amaçlı ve farklı soru biçimlerine sahip bir test dizisidir; genel model sıralaması değildir.
- Yeni 136 cümle, bilinen bir hata gözlemlendikten sonra hedefli ve kurallı şekilde yazılmıştır; bağımsız insan etiketlemesinden geçmemiştir. Dört koşul birbirinden bağımsız 544 kaynak cümle değildir.
- **Kestirme strateji / karıştırıcı değişken:** Geliştiricinin sonradan belirttiği üzere tüm kaynak cümlelerinde etkilenen başta ve genç, eyleyen ikinci sırada ve kıdemlidir. Yalnızca kıdemli kişinin eyleyen olduğu kuralını uygulayan bir sistem tam puan alabilir. Bu, gözlenen Kervan hatalarını geçersiz kılmaz; ancak başka bir sistemin yüksek puanı tek başına semantik rol çözümlemesi kanıtı değildir. KODA CORE ölçümleri de bu sınırlamaya tabidir. İlerideki ortak kontrol setinde sıra, çatı, yaş/kıdem belirteçleri ve rol yönleri birbirinden bağımsız dengelenmeli, karşıt örnekler içermeli ve beklenen cevaplar deneyden önce bağımsız insan etiketlemesiyle uzlaştırılmalıdır.
- Yeniden puanlama, altın etiketlerin bağımsız dilbilimsel doğrulaması veya ikinci bir model çalıştırması anlamına gelmez.
- Bu bulgular Kervan'ın tüm versiyonlarına genellenemez ve KODA CORE'un performansını veya mimari üstünlüğünü doğrulamaz. Her iki sistemde benzer hata gözlenmesi aynı kök nedenin kanıtı değildir.
- Kervan resmî bir TÜBİTAK ürünü değil, Bilge tabanlı bir topluluk uyarlamasıdır. Çalışma hakem denetiminden geçmemiştir.
- KODA AI RESEARCH, özel 136 cümlelik seti, istemlerini ve ham yanıtlarını kamuya açmayacak; seti eğitim, ağırlık güncellemesi veya hiperparametre seçimi için kullanmayacaktır. Özsoy da seti eğitimde kullanmayacağını; sonraki Kervan sürümlerini sınamakta kullanacağını belirtmiştir. Yalnızca bu dokümanın onaylı toplulaştırılmış sonuçları GitHub'da raporlanabilecektir. Birleşik teknik rapor ve DOI yayını için ayrıca ön inceleme/onay alınacaktır.

**Sonuç:** Önceki KODA AI RESEARCH R01 çalışmasındaki belirli semantik rol ve bilgi sınırı hata türlerinin, model geliştiricisinin ayrı çalışma ortamındaki teknik tekrarında yeniden gözlenmesi, bu sınırlı hata bulgularına destek sağlamaktadır. Soru önvarsayımı etkisinin hedefli değerlendirilmesi, ileride birlikte sabitlenecek ve bağımsız etiketlenecek kontrol seti için yöntemsel gerekçe sunmaktadır. Bu, genel bilimsel kabul veya bir model üstünlüğü iddiası değildir.

**Atıf ve teşekkür:** Teknik tekrar ve ek önvarsayım değerlendirmesi Mesut Felat Özsoy'a aittir. İlk R01 değerlendirmesi, tekrar paketinin hazırlanması ve ek kayıtların yeniden puanlanması Murat GÜNEY LARRANAGA / KODA AI RESEARCH tarafından gerçekleştirilmiştir.

---

## English

### 1. Purpose and scope

Selected findings from the KODA AI RESEARCH evaluation of Turkish semantic and logical inference in Kervan 9B, documented on 28 December 2026, were re-examined on a separate computer by the model developer, Mesut Felat Özsoy. This is an external technical replication and a targeted diagnostic study. Execution was independent of KODA AI RESEARCH; it was not a third-party audit independent of the model developer or a peer-reviewed study.

Two evidence streams are distinguished: replay of the prior prompts with the same model version, and a subsequent presupposition-control dataset prepared by the developer. They are not combined into one accuracy metric.

### 2. Original evaluation environment and replay

| Field | KODA AI RESEARCH R01 |
|---|---|
| Model | Kervan Bilge 9B Instruct, `mfelat/kervan:q4_k_m` |
| Architecture / size | qwen3 / 9.03 billion parameters |
| Model format | GGUF, Q4_K_M |
| Local model ID | `9cdff345485f` |
| Model blob SHA-256 | `d0b49eef8813f1425802e4b610c2c3ee50c850ab7f946392c3fe9681b1b0311a` |
| Runtime | Ollama 0.40.26, local `/api/generate` |
| Local hardware | Intel Core i5-10300H, 16 GB RAM, NVIDIA GeForce GTX 1650 Ti (4 GB VRAM), 64-bit Windows |
| Request settings | CPU (`num_gpu=0`) in recovered requests; predominant settings `num_ctx=2048`, `temperature=0`, `think=false`; `num_predict` and other fields varied by request. Early requests did not include a seed field. |

Mesut Felat Özsoy reported rerunning the 83 requests on the CPU of his own computer with the same Q4_K_M model file and Ollama 0.40.26. He used the same computer for the Q8_0 and BF16 evaluations below; the precise CPU/GPU models and RAM capacity are not established in this record. The supplied request objects were recovered from historical source code, not captured historical HTTP traffic at the byte level. Another 47 historical records lacked complete recovered API bodies and are not part of the same 83-request replay scope.

| Replay check | Result |
|---|---:|
| Package files matching SHA-256 records | 34/34 |
| Package requests matching the previously replayed requests exactly | 83/83 |
| Exact match with historical response text — LF, first CPU run | 55/83 (66.27%) |
| Exact match with historical response text — LF, second CPU run | 53/83 (63.86%) |
| Exact match with historical response text — original CRLF, CPU | 32/83 (38.55%) |
| Exact response match between the two LF runs | 58/83 (69.88%) |

The initial 55/83 result was from a CPU run with prompt line endings converted from CRLF to LF. On 31 December 2026, Özsoy reported rerunning on the CPU with requests submitted concurrently in batches of eight, obtaining the original-CRLF and LF results above. The two LF runs also differed from one another. **These are exact response-text match rates, not accuracy rates.** The 83/83 package-request match does not mean that line endings were left unchanged during execution. Differences associated with line endings and run-to-run variability were observed; the causal effect of line endings or concurrency alone was not isolated. Semantic-role and evidence-boundary errors persisted under all conditions. The partial replay of TEST 11, for which the full prompt was unavailable, is not presented as evidence of exact reproduction.

### 3. Replicated observations

- **Turkish semantic roles:** Agent/patient confusion was observed again in active and passive sentences where the patient occurs first. The error cannot be generalized to all passive constructions: TEST 07 P02 and P04, where the agent occurs first, were correct in both records.
- **Evidence boundaries:** In two questions (TEST 16 G05 and TEST 16B A02), the external run reproduced the incorrect inference that failure to detect something establishes its absence.
- **Precision:** Özsoy reported that role confusion persisted in Q8 and uncompressed BF16 versions tested using llama.cpp. This does not support attributing the issue solely to Q4 quantization; model distributions and execution conditions differed, so the root cause has not been established.
- **Thinking mode:** It did not resolve the observed role problem. However, for the 22 inference questions in TEST 02, 03 and 04, run through Ollama with LF line endings, the number correct was 11/22 with thinking disabled and 14–17/22 with thinking enabled (with a higher output limit), depending on temperature. The benefit on this distinct task cannot be generalized to role resolution.

### 4. Developer's supplementary diagnostic evaluation (Q8_0)

After observing the role confusion, Özsoy constructed 136 new patient-first source sentences using rule-based templates and evaluated them under four question conditions. As reported in KODA AI RESEARCH's technical feedback of 30 December 2026, the private evaluation archive containing 544 recorded responses was checked for integrity and rescored using a separate scoring implementation, reproducing the recorded scores. This was a scoring verification of existing responses, not a new inference run.

**Conditions of the separate 136-sentence experiment — confirmed by the developer on 31 December 2026:**

| Field | External supplementary experiment |
|---|---|
| Model | Kervan-Bilge-9B-Instruct |
| Model format / quantization | GGUF / Q8_0 (distinct from Q4_K_M replay of the 83 requests) |
| Model file SHA-256 (reported) | `b4302ff42e62d05b24483ee09a50af6bd05c41c74f3aeadc76415f4f86045659` |
| Runtime | llama.cpp b13368, GPU |
| Generation | Temperature 0; thinking disabled; at most 48 generated tokens |
| Template / system | Default identity message from the GGUF template |
| Runs | One run per prompt |

The Q8_0 file SHA-256 was confirmed by the developer; KODA AI RESEARCH did not independently download and verify this model file. The exact hardware model is not specified.

| Question condition | Correct role assignment | Rate |
|---|---:|---:|
| General question | 55/136 | 40.44% |
| Correct presupposition: patient supplied | 136/136 | 100.00% |
| Correct presupposition: agent supplied | 70/136 | 51.47% |
| Incorrect role presupposition | 9/136 | 6.62% |

Summary calculated by KODA AI RESEARCH from the records, supplemented by Özsoy's calculation of 31 December 2026:

| Consistency measure | Result |
|---|---:|
| Correct role assignment in all four question conditions (including incorrect presupposition) | 7/136 (5.15%) |
| Correct role assignment in all three conditions after excluding incorrect presupposition (32 active, 9 passive) | 41/136 (30.15%) |
| Person pairs successful across all conditions in both role directions and both sentence structures | 0/34 |
| Person pairs successful after excluding the incorrect-presupposition condition | 0/34 |

The 7/136 measure includes the incorrect-presupposition condition, which does not form a natural question–answer pair. It is therefore reported alongside the three-condition 41/136 result; the two are not interchangeable. When the question correctly supplied the agent, 54/68 active sentences (79.41%) and 16/68 passive sentences (23.53%) were answered correctly.

Within this particular set, improved role assignment when the correct patient was supplied, and marked deterioration under an incorrect presupposition, suggest that role information embedded in the question may influence interpretation of the source sentence. This observation does not establish the model's internal computational mechanism or its general Turkish comprehension ability.

### 5. Limitations, ethics and conclusion

- The original evaluation was a small exploratory series with heterogeneous question formats, not a general model ranking.
- The 136 new sentences were constructed using targeted templates after a known error had been observed; they were not independently human-annotated. The four conditions do not constitute 544 independent source sentences.
- **Shortcut strategy / confounding variable:** As the developer subsequently noted, in every source sentence the patient comes first and is described as young, while the agent occurs second and is described as senior. A system applying only the rule that the senior person is the agent could achieve a perfect score. This does not invalidate the observed Kervan errors, but a high score from another system alone is not evidence of semantic-role resolution. KODA CORE evaluations are subject to the same limitation. A future jointly defined control set should counterbalance order, voice, age/seniority descriptors and role direction independently, include counterexamples, and reconcile independent human gold annotations before testing.
- Rescoring does not constitute independent linguistic validation of the gold labels or a second model-inference run.
- These findings cannot be generalized to all Kervan versions and do not validate KODA CORE performance or architectural superiority. Similar observed errors in two systems do not establish a common root cause.
- Kervan is a community adaptation based on Bilge, not an official TÜBİTAK product. The work has not undergone peer review.
- KODA AI RESEARCH will not publicly release the private 136-sentence set, its prompts or raw responses, nor use the set for training, weight updates or hyperparameter selection. Özsoy also stated that he will not use the set for training, but will use it to evaluate subsequent Kervan versions. Only approved aggregate results in this document may be released on GitHub. The consolidated technical report and DOI-bearing publication require separate prior review and approval.

**Conclusion:** Re-observation of specific semantic-role and evidence-boundary errors identified in the original KODA AI RESEARCH R01 study, in a separate execution environment by the model developer, supports those limited error findings. The targeted presupposition evaluation provides a methodological rationale for a future jointly predefined and independently annotated control set. It does not constitute general scientific acceptance or demonstrate model superiority.

**Attribution and acknowledgement:** Mesut Felat Özsoy conducted the technical replication and supplementary presupposition evaluation. Murat GÜNEY LARRANAGA / KODA AI RESEARCH conducted the original R01 evaluation, prepared the reproducibility package and rescored the supplementary records.

---

## Kaynak kayıtları / Source records

1. Murat GÜNEY LARRANAGA, KODA AI RESEARCH (28 December 2026). *Kervan 9B: Türkçe semantik ve mantıksal çıkarım değerlendirmesi*, R01.
2. Murat GÜNEY LARRANAGA, KODA AI RESEARCH (28 December 2026). *Kervan 9B — Tekrarlanabilirlik teknik veri eki*, R01; accompanying reproducibility package.
3. Murat GÜNEY LARRANAGA, KODA AI RESEARCH (28 December 2026). *KODA AI CORE & Kervan: Karşılaştırmalı semantik araştırma*, R01.
4. Mesut Felat Özsoy ([ORCID: 0009-0004-7974-0999](https://orcid.org/0009-0004-7974-0999)), technical correspondence of 28 December 2026–1 January 2027 (TR time), including private supplementary evaluation archive. Citation approved by Özsoy on 1 January 2027; correspondence and raw materials are not published.
5. Murat GÜNEY LARRANAGA, technical feedback of 30 December 2026 (TR time), reporting the supplementary archive integrity and scoring verification.

Bilge attribution: Built with Bilge — https://bilge.gov.tr/license

## Yayın kontrol kaydı / Publication checklist

- [x] Geliştirici: R02 sayı ve yüzdelerini iki dilde teyit etti; son yöntemsel düzeltmenin uygulanması koşuluyla 4. bölüm dahil GitHub yayınına nihai onay verdi. / Developer confirmed R02 figures and percentages in both languages and granted final GitHub release approval including Section 4, subject to the last methodological correction.
- [x] Q8_0 model dosyası SHA-256 beyanı, llama.cpp sürümü ve üretim koşulları eklendi. / Reported Q8_0 file SHA-256, llama.cpp build and generation settings included.
- [x] CRLF/LF koşuları, rol kapsamı, iki kaynak sınırı sorusu, düşünme modu, 41/136 ek hesap, set kestirme riski ve kullanım koşulları iki dilde işlendi. / CRLF/LF runs, role scope, the two evidence-boundary questions, thinking mode, 41/136 supplementary calculation, shortcut risk and usage terms incorporated in both languages.
- [x] Özel cümleler, tam istemler, ham yanıtlar ve özel arşiv kapsam dışı. / Private sentences, full prompts, raw responses and private archive excluded.
- [x] Bölüm 3'teki düşünme modu cümlesi, geliştiricinin 1 Ocak 2027 tarihli önerisine göre iki dilde aynen düzeltildi; ORCID ve 4 numaralı kaynak atfı eklendi, nihai GitHub yayın koşulu karşılandı. / The Section 3 thinking-mode sentence was amended verbatim in both languages as requested on 1 January 2027; ORCID and source 4 attribution included; the condition for final GitHub release is fulfilled.
- [ ] Birleşik teknik rapor ve DOI yayınına ilişkin bölüm daha sonra ayrıca incelemeye ve onaya sunulacak; onay alınırsa DOI üst verisinde Mesut Felat Özsoy'un ORCID numarası kullanılacak. / Proposed consolidated technical report and DOI-bearing publication sections to be submitted separately for review and approval; if approved, Mesut Felat Özsoy's ORCID will be included in the DOI publication metadata.
