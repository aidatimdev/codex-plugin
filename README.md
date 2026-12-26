# Aidatım Şirket: Codex ve ChatGPT eklentisi

Aidatım, site ve apartman yönetim şirketlerinin kullandığı yönetim yazılımıdır. Bu eklenti Codex'i Aidatım Şirket hesabınıza bağlar ve Codex'e Aidatım işlerinin adımlarını öğretir. Adres ya da anahtar kopyalamazsınız; bağlantı adresi herkes için aynıdır ve eklentide hazır gelir. Girişi tarayıcıda panel e-posta adresiniz ve parolanızla yaparsınız.

Eklentide iki parça vardır:

- **Aidatım bağlantısı:** Codex'in Aidatım kayıtlarınızı okumasını ve izin verdiğinizde kayıt hazırlamasını sağlar.
- **Aidatım Şirket becerisi:** fatura işleme, tahsilat, borçlandırma, malik değişikliği, ay sonu raporu ve borçlu takibi gibi işlerin sırasını ve kurallarını anlatır.

## Neler sorabilirsiniz

- "A Blok 5 numaranın güncel borcu ne kadar?"
- "Bu ayın tahsilat özetini çıkar."
- "Şu faturayı masraf olarak kaydet."
- "Yönetim kurulu için ay sonu raporu hazırla."
- "Borcu olan daireleri listele."
- "Kasalardaki güncel bakiyeleri göster."

## Gerekenler

- Aidatım Şirket panelinde bir kullanıcı hesabı.
- Şirketinizde yapay zekâ bağlantısının açık olması. Bu özellik her şirkette açık değildir. Açık değilse giriş adımında bunu belirten bir ileti görürsünüz; şirket yetkilinize başvurun.
- Codex (komut satırı ya da masaüstü uygulaması). Codex'in IDE eklentisi eklenti kurmayı desteklemez; orada Yalnız bağlantı komutunu kullanın.

## Kurulum

Terminalde:

```sh
codex plugin marketplace add aidatimdev/codex-plugin
codex plugin add aidatim-sirket@aidatim
codex mcp login aidatim
```

Son komut tarayıcıyı açar. Giriş bitince yeni bir Codex oturumu başlatın.

Codex oturumunun içinden kurmak için `/plugins` yazın, **Aidatım Şirket** eklentisini seçin.

### Yalnız bağlantı (beceri olmadan)

```sh
codex mcp add aidatim --url https://mcp.aidatim.ai/sirket
```

Codex girişi kendisi başlatır. Bu ayar komut satırı, masaüstü uygulaması ve IDE eklentisinde ortaktır.

### ChatGPT

ChatGPT'de özel bağlantı yalnız web sürümünde ve Business, Enterprise, Edu planlarında eklenebilir; Business planında yönetici ekler.

1. <https://chatgpt.com/plugins> sayfasında artı düğmesine basın ve **Add custom MCP server** seçin.
2. Ad olarak `Aidatım`, sunucu adresi olarak `https://mcp.aidatim.ai/sirket` yazın. Kimlik doğrulama olarak **OAuth** seçin.
3. Uyarıyı onaylayın, **Create as a plugin** ile oluşturun ve kurun.

## İlk giriş

1. Tarayıcıda açılan Aidatım giriş sayfasında panel e-posta adresiniz ve parolanızla giriş yapın.
2. Birden çok şirketiniz varsa girişten sonra bağlanacak şirketi seçin.
3. Codex'in görebileceği bölümleri ve tesisleri seçin, ardından izin verin.

Bağlantı artık **Ayarlar → Yapay Zekâ Bağlantılarım** ekranında görünür.

## Güvenlik

- Codex yalnız sizin panel yetkinizin kapsadığı kayıtları görür. Hangi bölümlerin ve tesislerin açılacağını bağlanırken siz seçersiniz.
- Bağlantı varsayılan olarak yalnız okur.
- Şirketinizde kayıt oluşturma açıksa her işlem önce önizleme olarak hazırlanır. Siz açıkça onaylamadan kayıt oluşmaz. Şirketiniz onayın yalnız panelden verilmesini de seçebilir.
- Tahsilat, masraf ve borçlandırma kayıtları muhasebe kaydıdır. Bağlantı para aktarmaz, kart ya da banka işlemi başlatmaz.
- Kayıt silme, makbuz iptali, kullanıcı ve yetki işlemleri, SMS ve toplu mesaj gönderimi bu bağlantıdan yapılmaz.
- Parolanızı yalnız tarayıcıda açılan Aidatım giriş sayfasına yazın. Eklentiye ya da sohbete parola ve anahtar yazılmaz.
- Bağlantıyı panelde **Ayarlar → Yapay Zekâ Bağlantılarım** ekranından istediğiniz an iptal edebilirsiniz.

## Güncelleme ve kaldırma

```sh
codex plugin marketplace upgrade
codex plugin remove aidatim-sirket@aidatim
```

Kaldırmak paneldeki bağlantıyı iptal etmez. Bağlantıyı ayrıca **Yapay Zekâ Bağlantılarım** ekranından iptal edin.

## Sorun giderme

| Durum | Ne yapmalı |
| --- | --- |
| Girişte "bağlantı kapalı" iletisi | Özellik şirketinizde açık değil. Şirket yetkilinize başvurun. |
| "E-posta ya da parola hatalı" iletisi | Aidatım Şirket panelinde kullandığınız e-posta adresini ve parolayı yazın. |
| Codex Aidatım kayıtlarını göremediğini söylüyor | `codex mcp list` ile bağlantının durumuna bakın; giriş yapılmamışsa `codex mcp login aidatim` çalıştırın. |
| Bir iş için araç yok deniyor | O bölüm bağlantıya açılmamış. Bağlantıyı iptal edip daha geniş izinle yeniden bağlanın ya da işi panelden yapın. |
| İşlem "onay bekliyor" diyor | Panelde **Onay Bekleyen İşlemler** ekranını açın. |

## Elle bağlantı

Tarayıcıyla giriş yapamıyorsanız panelde **Ayarlar → Yapay Zekâ Bağlantılarım** ekranından erişim anahtarı oluşturup bağlantı adresiyle birlikte kullanabilirsiniz. Anahtarı kimseyle paylaşmayın.

## Destek

<https://aidatim.ai/iletisim>

## Lisans

Bu depodaki dosyalar MIT lisansıyla sunulur; ayrıntı için `LICENSE` dosyasına bakın. Yayıncı: Backhub Yazılım Anonim Şirketi. Aidatım adı ve logosu bu lisansın kapsamında değildir. Aidatım hizmetinin kullanımı kendi kullanım koşullarına bağlıdır: <https://aidatim.ai/kullanim-kosullari>

---

## English

Aidatım is property management software used by site and apartment management companies in Türkiye. This plugin connects Codex to your Aidatım Şirket (company panel) account and adds a skill that teaches Codex the steps of common Aidatım tasks: invoices and expenses, collections, monthly charges, owner and tenant changes, month-end reports and debtor follow-up.

```sh
codex plugin marketplace add aidatimdev/codex-plugin
codex plugin add aidatim-sirket@aidatim
codex mcp login aidatim
```

Sign in on the Aidatım page in your browser with your panel e-mail address and password. No address or key is copied.

- You need an Aidatım Şirket user account, and the AI connection must be enabled for your company. It is not enabled for every company.
- The connection address is the same for everyone. If you work with more than one company, you choose one after signing in.
- The connection is read-only by default. Where a company enables record creation, every operation is prepared as a preview first and nothing is saved without your explicit approval.
- The connection never moves money and never deletes records.
- The skill and the tool descriptions are in Turkish.

Support: <https://aidatim.ai/iletisim>
