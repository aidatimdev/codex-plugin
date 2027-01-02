# Aidatım Şirket: Codex ve ChatGPT eklentisi

Aidatım, site ve apartman yönetim şirketlerinin kullandığı yönetim yazılımıdır. Bu eklenti Codex'i Aidatım Şirket hesabınıza bağlar ve Codex'e Aidatım işlerinin adımlarını öğretir. Adres ya da anahtar kopyalamazsınız; bağlantı adresi herkes için aynıdır ve eklentide hazır gelir. Girişi tarayıcıda panel e-posta adresiniz ve parolanızla yaparsınız.

Eklentide iki parça vardır:

- **Aidatım bağlantısı:** Codex'in Aidatım kayıtlarınızı okumasını ve izin verdiğinizde kayıt hazırlamasını sağlar.
- **Aidatım Şirket becerisi:** fatura işleme, tahsilat, borçlandırma, malik değişikliği, ay sonu raporu, borçlu takibi ve ofis kartlarının kurulumu gibi işlerin sırasını ve kurallarını anlatır.

Her yapay zekâ uygulamasında hem bağlantı hem beceri gerekir. Bağlantı kayıtlara erişir, beceri ise işlerin nasıl yürütüleceğini öğretir. Yalnız bağlantıyı eklerseniz beceri yüklenmez. Bu durumda ortak Aidatım Şirket becerisini ayrıca etkinleştirin.

## Neler sorabilirsiniz

- "A Blok 5 numaranın güncel borcu ne kadar?"
- "Bu ayın tahsilat özetini çıkar."
- "Şu faturayı masraf olarak kaydet."
- "Yönetim kurulu için ay sonu raporu hazırla."
- "Borcu olan daireleri listele."
- "Kasalardaki güncel bakiyeleri göster."
- "Birimlerimi ve açık işleri göster."

## Gerekenler

- Aidatım Şirket panelinde bir kullanıcı hesabı.
- Şirketinizde yapay zekâ bağlantısının kapatılmamış olması. Bağlantı şirketlerde varsayılan olarak açıktır; şirketiniz ya da Aidatım kapatmışsa giriş adımında bunu belirten bir ileti görürsünüz, şirket yetkilinize başvurun.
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

ChatGPT'de özel MCP bağlantısı yalnız web sürümünde eklenir. Business planında çalışma alanı yöneticisi ya da sahibi, Enterprise ve Edu planlarında yönetici, sahip ya da bağlanmaya yetkilendirilmiş üye ekleyebilir. Ayrıntı OpenAI'ın resmi yönergesindedir <https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt>

ChatGPT bağlantısı özel OAuth kullanır; araç şemasını ve izinleri bağlantı adresindeki sunucudan kendisi alır, bunları elle girmezsiniz.

1. <https://chatgpt.com/plugins> sayfasında artı düğmesine basın ve **Add custom MCP server** seçin.
2. Ad olarak `Aidatım`, sunucu adresi olarak `https://mcp.aidatim.ai/sirket` yazın. Kimlik doğrulama olarak **OAuth** seçin.
3. Uyarıyı onaylayın, **Create as a plugin** ile oluşturun ve kurun.

## İlk giriş

1. Tarayıcıda açılan Aidatım giriş sayfasında panel e-posta adresiniz ve parolanızla giriş yapın.
2. Birden çok şirketiniz varsa girişten sonra bağlanacak şirketi seçin.
3. Codex'in görebileceği bölümleri ve tesisleri seçin, ardından izin verin.

Bağlantı artık **Ayarlar → Yapay Zekâ Bağlantılarım** ekranında görünür.

## Ofisinizi ilk kez kullanma

Her yapay zekâ uygulamasında bağlantı ve Aidatım Şirket becerisi birlikte gerekir. Bağlantıyı kurduktan sonra şu sırayı izleyin.

1. **Önce yalnız okuyun.** Asistana "Birimlerimi ve açık işleri göster." yazın. Bağlantınızın görebildiği birimler, tesisler ve açık işler listelenir. Bu adım hiçbir şey kaydetmez. Liste boşsa henüz kurulmuş birim yoktur.
2. **Ofis kartı tanımlamak isterseniz** bağlantıya yazma izni vermiş ve hesap yetkilisi olmanız gerekir. Asistan sorumlu kişiyi, tesisi ve iş türünü seçeneklerden seçtirir. Sonra kaydı önizleme olarak hazırlar. Siz açıkça onaylamadan kayıt oluşmaz.
3. **Onaydan sonra geri okuma.** Asistan kaydı yeniden okuyup önizlemeyle karşılaştırır. Aynı soruyu bağlı olduğunuz başka bir uygulamada sorduğunuzda aynı birimleri görmelisiniz. Bağlantının tesis kapsamı daha darsa daha az kayıt görünebilir.

> **Siz:** Raporlama için yalnız okuyan bir ofis kartı hazırlar mısın?
>
> **Asistan:** Sorumlu kişiyi ve tesisi seçeneklerden seçelim. Sonra önizlemeyi göstereceğim. Onayınızdan önce kayıt oluşmaz.

Tanımlı bir ofis kartı kendiliğinden çalışmaz. Asistan işi siz istediğinizde yapar. Zamanlanmış kontrolün düzenli çalışması için hizmet tarafında etkin bir tetikleyici ve uygun bir takvim gerekir. Bu her şirkette kurulu değildir.

**Normal işlem ile takip farklıdır.** Normal işlem, tahsilat ya da ofis kartı gibi bir kaydı önizleme ve açık onayla oluşturur. Takip ise bir birimin açık işini izleyen ayrı bir kayıttır. Yalnız siz istediğinizde açılır ve hiçbir işlemin onayı yerine geçmez. Takip her bağlantıda uygun olmayabilir. Uygun değilse asistan nedenini söyler.

## Güvenlik

- Codex yalnız sizin panel yetkinizin kapsadığı kayıtları görür. Hangi bölümlerin ve tesislerin açılacağını bağlanırken siz seçersiniz.
- Bağlantı varsayılan olarak yalnız okur. İşlem yapmak için gerekli modüle yazma iznini yeni yetkilendirmede siz verirsiniz. Yalnız okuma isteyen uygulamalar bu yetkilendirmede salt okunur kalır.
- Şirketinizde yazma açıksa her işlem ayrı önizleme ve açık onay gerektirir. Şirketiniz onayın yalnız panelden verilmesini de seçebilir.
- Tahsilat, masraf ve borçlandırma kayıtları muhasebe kaydıdır. Bağlantı para aktarmaz, kart ya da banka işlemi başlatmaz.
- Duyuru ve mesaj hazırlığında önizlemede gösterilen kapsamı, dış etkiyi ve varsa SMS kredi üst sınırını onaylayın. Kuyruğa alınan ve alıcısına ulaşan mesajlar ayrı izlenir.
- İletişim yazma izni ve ayrıca duyuru silme izni olan hesap yetkilisi, araç sunuluyorsa tek bir tesis duyurusunun kalıcı silinmesi için önizleme alabilir. Karar yalnız Şirket panelinde **Onay Bekleyen İşlemler** ekranından verilir. Sakin veya mali kayıt silme, toplu ya da şirket geneli silme, makbuz iptali ve kullanıcı yetkisi işlemleri bağlantının kapsamı dışındadır.
- Parolanızı yalnız tarayıcıda açılan Aidatım giriş sayfasına yazın. Eklentiye ya da sohbete parola ve anahtar yazılmaz.
- Bağlantıyı panelde **Ayarlar → Yapay Zekâ Bağlantılarım** ekranından istediğiniz an iptal edebilirsiniz.

## Bağlantı izni

Giriş sonrası Aidatım sayfasında hangi bölümlerin ve tesislerin açılacağını siz seçersiniz. Varsayılan **Yalnız görür**'dür. **İşlem yapar** kendiliğinden gelmez, bağlantı izin ekranından özellikle seçilmelidir. Yalnız ihtiyacınız olan bölümü ve tesisi açın.

Girişi yalnız gerekli kapsamlarla başlatabilirsiniz. Örnek, okuma ve örnek rapor yazma:

```sh
codex mcp login aidatim --scopes portfoy:oku,muhasebe:oku,odeme:oku,rapor:oku,hukuk:oku,iletisim:oku,teknik:oku,rapor:yaz,offline_access
```

`:yaz` ile biten kapsamlar kendiliğinden açılmaz. Yalnız gerekenleri isteğe göre ekleyin.

Kayıt oluşturma ve toplu ve mali işlemler şirket düzeyinde de açık olmalıdır. Bunu Şirket panelinde hesap yetkilisi **Yapay Zekâ Bağlantıları → İzinler** ekranından verir. Bağlandıktan sonra asistana bağlantıyı doğrulatın: `baglanti_bilgisi` verdiğiniz izni ve işlem onayı yolunu gösterir. Mali işlemde panel onayı ve tutar teyidi gerekebilir.

MCP bağlantısı eklemek tek başına yerel beceriyi yüklemez. Codex'te eklentiyi kurduysanız beceri birlikte gelir. Yalnız bağlantıyı eklediyseniz Aidatım Şirket becerisini ayrıca etkinleştirin. ChatGPT'de ise bağlantı yalnız erişimi kurar. Ofis işlerinin doğru yürümesi için Aidatım Şirket becerisinin hazır ortak yönergesini ChatGPT'de proje veya özel talimat alanına ekleyin.

Bağlantı sınırına takılırsanız yalnız kendi kurduğunuz ve kullanmadığınız deneme bağlantılarını **Yapay Zekâ Bağlantılarım** ekranından kapatın.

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

Every AI app needs both the connection and the skill. Adding only the connection does not load the skill, so also enable the shared Aidatım Şirket skill.

```sh
codex plugin marketplace add aidatimdev/codex-plugin
codex plugin add aidatim-sirket@aidatim
codex mcp login aidatim
```

Sign in on the Aidatım page in your browser with your panel e-mail address and password. No address or key is copied.

- You need an Aidatım Şirket user account, and the AI connection must not be switched off for your company. It is on by default; if your company or Aidatım has switched it off, you see a message at sign-in and should contact your company administrator.
- The connection address is the same for everyone. If you work with more than one company, you choose one after signing in.
- The connection is read-only by default. Grant write access to the relevant module when you authorize again. A client that requests read-only access stays read-only for that authorization. Each operation requires its own preview and explicit approval.
- If the tool is available, account administrators with Communications write access and separate announcement deletion permission can preview permanent deletion of one announcement directly linked to one facility. Approve it only under Pending Approvals in the Şirket panel. Resident and financial record deletion, company-wide and bulk deletion, receipt voiding and money transfers are outside the connection's scope.
- The skill and the tool descriptions are in Turkish.

First use of the office

1. Start read-only. Ask "Birimlerimi ve açık işleri göster." which means "Show my units and open jobs." The assistant lists the units, facilities and open jobs your connection can see. Nothing is saved.
2. To define an office card, the connection needs write permission and you must be the account administrator. The assistant lets you pick the owner, facility and job type from the options. Then it prepares the record as a preview. Nothing is saved until you explicitly approve.
3. After approval the assistant reads the record back and compares it with the preview. Ask the same question in another connected AI app and you should see the same units. You may see fewer if that connection has a narrower facility scope.

> **You:** Can you prepare a read-only office card for reporting?
>
> **Assistant:** Let's pick the owner and facility from the options. Then I will show you the preview. Nothing is saved before you approve.

A defined office card does not run by itself. The assistant works when you ask. Scheduled checks need an active trigger on the service side and a suitable schedule, which is not set up for every company. An ordinary operation creates a record with a preview and explicit approval. Follow-up is a separate job record. It opens only when you ask, may not be available on every connection, and never replaces the approval of an operation.
