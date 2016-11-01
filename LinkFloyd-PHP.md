# Linkfloyd2

Linkfloyd insanlar yerine konuları takip edebildiğimiz, bir sosyal imleme ve paylaşım servisidir.

## Birimler:

Bu bölümde projenin yetişkin hale geldiğinde sahip olacağı birimleri ve bu birimlerin özelliklerinini lkonseptin sahip olacağı özellikleri anlattım.

### Kullanıcılar ###

Sistemi kullanan kişidir. Bir gösterim adına ve URL dostu bir takoza sahiptir. Bu kişi şunları yapabilir:

 * Konulara abone olabilir.
 * Siteye gönderilmiş bütün gönderileri, abone olduğu konulara gönderilmiş gönderileri, bir konudaki gönderileri ve kendi için bir listeye kaydettiği gönderileri listeleyebilir.
 * Gönderi oluşturabilir, kendi gönderilerini silebilir ya da düzenleyebilir.
 * Gönderilere yorum ekleyebilir, kendi yorumlarını düzenleyebilir ve silebilir.
 * Bir gönderinin görünürlüğünü arttırmak için onu önemli olarak işaretleyebilir ya da bu işareti kaldırabilir.
 * Bir gönderiyi kendi listelerinden birine ekleyebilir ya da çıkartabilir.
 * Kendini tanıtacak profil sayfası hazırlayabilir.
 * Bildirim seçeneklerini düzenleyebilir.
 * Şifresini değiştirebilir.
 * Kullanıcılara engelleyebilir, engellediği kişilerden engel kaldırabilir.
 * Engellemediği ve engellenmediği kullanıcılara mesaj atabilir.
 * Engellediği kullanıcılara ait bütün içerikler bütün listelemelerde yok sayılır.
 * Hesabını kapatabilir.

### Konular ### 

Gönderilerin bağlı olacağı etikettir. Bir görüntüleme ismine ve URL dostu bir takoza sahip olur. Kullanıcılar konulara abone olabilirler. Konular, gönderiler oluşturulurken eğer sistemde yoksa otomatik olarak oluşturulurlar. Bir gönderi birden fazla konuyla bağlantılı olabilir.

### Gönderiler ###

Bir kullanıcının en az bir konuyla ilişkilendirdiği paylaşımdır. En az bir bağlantı, bir başlık ve bir konu içerir. Gönderiler kullanıcılar tarafından "önemli" olarak işaretlenebilir bu gönderinin daha üst sıralarda listelenmesini sağlar fakat zaman içerisinde gerilere düşer. Listeleme algoritmaları bölümünde bu konuya değinilecektir.

### Listeler ### 

Kullanıcılar gönderileri kendilerine ait listelere kaydedebilirler. Bu listeler sadece kullanıcının kendisi tarafından görüntülenebilir. Örneğin bir kullanıcı "Frontend Yazıları" adında bir liste oluşturabilir ve takip ettiği konulardan istediği gönderileri bu listelere kaydeder.

### Yorumlar ###

Kullanıcıların gönderilerin altına göndereceği metinlerdir. Gönderiler markdown işaretleyicisinin basitleştirilmiş bir versionunu kullanırlar. Bu version şu işaretleyici özelliklerini destekler:

 * Paragraf
 * Kod bloğu
 * Link verme 
 * Yorum yapmış diğer kullanıcılara ithafta bulunma (@)

### Gazete ### 

Kullanıcının tercihlerine göre günlük ya da haftalık olarak kullanıcılara gönderilecek takip ettiği konulara gelen yeni gönderilerin listelendiği epostalardır.

### Bildirim ###

Kullanıcıların sistemle ilgili bildirimleri alacağı e-postalardır. Şu durumlarda gönderilir/gönderilebilir:

  * Yaptığı gönderi yeni yorum aldı (Seçimli)
  * Bir gönderimde mention aldı (Seçimli)
  * Yeni bir mesaj aldı (Seçimli)
  * Kayıt oldu ve eposta adresini onaylatması gerekiyor (Zorunlu)
  * Şifresini değiştirmek istedi ve bu talebi yapan kişinin kendisi olduğunu onaylatmak istiyor (Zorunlu)
  * Eposta adresini değiştirdi, ve yeni eposta adresini onaylatması gerekiyor (Zorunlu)

## Sayfalar ##

### Ana Sayfa ###

Burada kullanıcı yapılmış gönderileri listeler, listeleme yaparken "Takip Ettiğim Konular" ve "Her Şey" olmak üzere iki tip listeleme yapabilir. Bu listelemelerde ise sıraya koyma işi için iki farklı opsiyon bulunur "Gündemde", "Tartışmalılar", "En İyiler".

**Listeleme Metodları**:

 * Takip Ettiğim Konular: Kullanıcının takibe aldığı konuları listeler.
 * Her Şey: Siteye düşmüş bütün gönderileri listeler.

**Dizilim Metodları**:

 * Gündemde: "Gündemde Algoritması" adlı bölümde anlatılacak şelilde dizilim yapar.
 * Tartışmalılar: En çok yorum alan gönderiler başa gelecek şekilde dizilim yapar.
 * En İyiler: En çok beğeni almış gönderileri başa alacak şekilde dizilim yapar.

Listeleme Görünümü şuna benzer olacaktır:

 > I 13 En sevdiğim şarkıyı burada paylaşıyorum -> 

### Konu Listeleme Sayfası ### 

Bir 
