# IDS ve IPS Farkları

## 1. Amaç
Açık örnek günlükler üzerinden IDS (saldırı tespit) ve IPS (saldırı önleme) sistemlerinin uyarı ve engelleme davranışlarını karşılaştırmak.

## 2. Kavramlar
- **IDS:** Trafiğin kopyasını (SPAN/TAP) izler, şüpheli durumda yalnızca uyarı üretir. Trafiği etkilemez.
- **IPS:** Trafiğin yolu üzerinde (inline) çalışır; şüpheli paketi düşürür veya reddeder.
- **Suricata:** Hem IDS hem IPS modunda çalışabilen açık kaynaklı bir motordur. Kural eylemleri: `alert`, `drop`, `reject`, `pass`.

## 3. Yöntem
1. Suricata belgelerinde kural eylemleri ve IDS/IPS (inline) modu incelendi.
2. Suricata belgelerindeki açık eve.json örnek günlükleri ve alert.action alanı (allowed / blocked) incelendi; bu yapıya uygun örnek kayıtlar hazırlandı.
3. Aynı kuralın alert ve drop sürümleri için beklenen günlük farkı örnek kayıtlarla gösterildi.
4. Sonuçlar matriste toplandı.

Örnek kurallar:
```
alert http any any -> any any (msg:"ORNEK test"; http.uri; content:"/test"; sid:1000001; rev:1;)
drop  http any any -> any any (msg:"ORNEK test"; http.uri; content:"/test"; sid:1000001; rev:1;)
```
Bu iki kural aynı anda kullanılmaz; IDS modunda alert, IPS modunda drop sürümü kullanılır.

drop eyleminin gerçekten paketi düşürmesi için Suricata'nın inline (IPS) modda çalışması gerekir (örn. NFQUEUE veya AF_PACKET copy-mode: ips). IDS modunda drop kuralı paketi engellemez; olay yalnızca loglanır.

## 4. Örnek günlük karşılaştırması
  `eve-ornek.json` dosyasında iki örnek kayıt vardır; bu kayıtlar Suricata belgelerine dayanarak oluşturulmuş açıklama amaçlı örneklerdir.

| Alan | IDS (alert) | IPS (drop) |
|---|---|---|
| alert.action | allowed | blocked |
| Trafik | İletilir | Düşürülür |

## 5. Karşılaştırma matrisi
| Kriter | IDS | IPS |
|---|---|---|
| Konum | Ağ kopyası (SPAN/TAP) | Trafiğin üzerinde (inline) |
| Çalışma şekli | Pasif | Aktif |
| Eylem | Uyarı üretir | Engeller / düşürür |
| Trafiğe etkisi | Yok | Gecikme, kesinti riski |
| Yanlış pozitif etkisi | Gereksiz uyarı | Meşru trafik engellenebilir |
| Tek hata noktası | Hayır | Evet (inline ise) |
| Suricata eylemi | `alert` | `drop`, `reject` |

## 6. Sonuç ve değerlendirme
**Beklenen davranışla karşılaştırma:** Bu çalışmada gerçek bir Suricata testi yapılmamıştır; örnek günlükler Suricata belgelerine dayanarak oluşturulmuştur. Belgelere göre IDS modunda alert.action değeri allowed, IPS (inline) modunda drop kuralı için blocked olarak beklenir. Örnek kayıtlar bu beklenen davranışla uyumludur.

**Çıkarımlar:**
1. IPS daha güçlü koruma sağlar, ancak yanlış pozitif durumunda hizmet kesintisine yol açabilir.
2. Kuralları önce IDS modunda ayarlayıp doğruladıktan sonra IPS'e geçmek daha güvenlidir.

**Sınırlılıklar:**
- Örnek günlükler küçük ve sınırlıdır.
- Gerçek inline ağ ortamında performans testi yapılmadı.
- Kural seti sınırlıdır.

## Kaynaklar
- Suricata Documentation: https://docs.suricata.io
- Suricata Documentation, Eve JSON Format: https://docs.suricata.io/en/latest/output/eve/eve-json-format.html
