# Sera

![Sera, açık ve koyu görünüm](ekran/kapak.png)

Hizmetlerinizin çalışıp çalışmadığını müşterilerinize tek sayfada gösteren WISECP modülü. Kesintiyi bir kez yazarsınız, herkes görür.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-1.png" width="100%" alt="Durum sayfası">
            <h3>Durum Sayfası Açar</h3>
            <p>Müşteriniz giriş yapmadan bakar, neyin çalıştığını görür.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-2.png" width="100%" alt="Süren kesinti">
            <h3>Kesintiyi Duyurur</h3>
            <p>Bir cümle yazarsınız, düzelene kadar gelişmeleri altına eklersiniz.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-3.png" width="100%" alt="Planlı bakım">
            <h3>Bakımı Önceden Söyler</h3>
            <p>Ne zaman başlayıp ne zaman biteceği sayfada görünür.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-4.png" width="100%" alt="E-posta aboneliği">
            <h3>Müşteriye Haber Verir</h3>
            <p>Abone olan müşteriye kesinti ve bakımlar e-postayla gider.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. Sağdaki **Releases** (sürümler) bölümünden `Sera-0.2.0.zip` dosyasını indirin.
2. WISECP’de **Araçlar → Eklentiler** sayfasını açın, **Yeni Eklenti Yükle** ile bu dosyayı seçin.
3. Modülü etkinleştirin. Sol menüde **Domatesli** başlığının altında açılır.
4. WISECP’de **Ayarlar → Otomasyon** sayfasını açın ve zamanlanmış görevlerin çalıştığını denetleyin. Modül bilgilerini bu görevlerle yeniler.

## Güncelleme

Yeni sürüm çıkınca modülün ekranında yazar. Yeni dosyayı aynı yerden, **Yeni Eklenti Yükle** ile yükleyin. Kayıtlarınız ve ayarlarınız yerinde kalır.

## Başlarken

1. **Hizmetler**’e müşterinizin göreceği adları ekleyin. İsterseniz yoklanacak bir adres de yazın.
2. **Durum Sayfasını Aç**’a basın ve bağlantıyı müşterilerinizle paylaşın.
3. Bir sorun çıkınca **Kesinti Duyur**’a basıp tek cümle yazın. Sayfadan abone olan müşterilere e-postayla da gider.

## Güvenlik

- Kesintiyi kendiliğinden duyurmaz. Yanıt vermeyen adresi yalnızca size gösterir.
- E-posta yalnızca kendi isteğiyle abone olan müşteriye gider, müşteri aynı sayfadan ayrılabilir.
- Durum sayfasında müşteri bilgisi bulunmaz, yalnızca sizin yazdıklarınız görünür.
- Ayrıntılar: [Gizlilik](PRIVACY.md)

Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Sera bağımsız bir üründür, WISECP ile bağlantılı değildir.
