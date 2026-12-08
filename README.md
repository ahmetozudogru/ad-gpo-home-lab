# Active Directory & GPO Home Lab

VirtualBox üzerinde sıfırdan kurduğum, tek domain controller ve tek client'tan oluşan bir Active Directory laboratuvarı. Amaç; domain kurulumu, OU tasarımı, GPO yönetimi, MSI ile yazılım dağıtımı, paylaşım izinleri ve disk kotası gibi kurumsal Windows yönetim işlerini uygulamalı olarak pekiştirmek.

> Bu lab izole bir test ortamıdır. Kullanılan tüm hesaplar ve parolalar yalnızca lab için oluşturulmuştur.

## Mimari

| VM | İşletim sistemi | Rol | IP |
|---|---|---|---|
| `DC01` | Windows Server 2022 Standard Evaluation (Desktop Experience) | Domain Controller, DNS, dosya sunucusu | `192.168.10.10` |
| `CLIENT01` | Windows 10 Pro | Domain'e üye istemci | `192.168.10.20` |

- **Domain:** `lab.local` (NetBIOS: `LAB`)
- **Ağ:** VirtualBox Internal Network (`labnet`), DHCP yok, IP'ler elle verildi. Client'ın DNS sunucusu DC01 (`192.168.10.10`).
- **Sanallaştırma:** Oracle VirtualBox

**Görsel 01a: VirtualBox VM listesi**

![01a - VirtualBox VM listesi](screenshots/01a.png)

**Görsel 01b: CLIENT01 ağ ayarı**

![01b - CLIENT01 ağ ayarı](screenshots/01b.png)

## Yapılanlar

### 1. Ağ ve Domain Controller kurulumu
- İki VM'e sabit IP verildi, DC01'in DNS'i kendisi olarak ayarlandı.
- AD DS rolü eklendi, `lab.local` adıyla yeni bir forest oluşturuldu (DNS rolü birlikte kuruldu).
- Doğrulama: `Get-ADDomain` ve `dcdiag`.

**Görsel 02: DC01 statik IP**

![02 - DC01 statik IP](screenshots/02.png)

**Görsel 03: AD DS rol kurulumu**

![03 - AD DS rol kurulumu](screenshots/03.png)

**Görsel 04: Yeni forest**

![04 - Yeni forest](screenshots/04.png)

**Görsel 05: Get-ADDomain çıktısı**

![05 - Get-ADDomain çıktısı](screenshots/05.png)

**Görsel 06: dcdiag çıktısı**

![06 - dcdiag çıktısı](screenshots/06.png)

### 2. OU yapısı, kullanıcılar ve grup
- `Sirket` adlı üst OU altında `Kullanicilar`, `Bilgisayarlar` ve `Gruplar` OU'ları oluşturuldu.
- İki test kullanıcısı (`test.user1`, `test.user2`) ve `BT-Ekibi` güvenlik grubu eklendi. `test.user1`, `BT-Ekibi` üyesi.

**Görsel 07: OU yapısı**

![07 - OU yapısı](screenshots/07.png)

**Görsel 08a: Kullanıcılar**

![08a - Kullanıcılar](screenshots/08a.png)

**Görsel 08b: BT-Ekibi grubu**

![08b - BT-Ekibi grubu](screenshots/08b.png)

### 3. Client'ı domain'e alma
- CLIENT01'in IP ve DNS ayarı yapıldı, `nslookup lab.local` ile DC01'in bulunduğu doğrulandı.
- Client `lab.local` domain'ine katıldı ve bilgisayar nesnesi `Sirket\Bilgisayarlar` OU'suna taşındı.
- `LAB\test.user1` ile domain girişi test edildi.

**Görsel 09: CLIENT01 IP ayarı**

![09 - CLIENT01 IP ayarı](screenshots/09.png)

**Görsel 10: Domain'e katılım**

![10 - Domain'e katılım](screenshots/10.png)

**Görsel 11: Bilgisayar nesnesi doğru OU'da**

![11 - Bilgisayar nesnesi doğru OU'da](screenshots/11.png)

### 4. Group Policy Objects

| GPO | Tür | Amaç |
|---|---|---|
| `GPO-Wallpaper` | User Configuration | Masaüstü arka planını paylaşımdaki bir resme ayarlar |
| `GPO-Logon-Mesaji` | Computer Configuration | Oturum açmadan önce uyarı mesajı gösterir |
| `GPO-ControlPanel-Kisit` | User Configuration | Denetim Masası ve Ayarlar erişimini engeller |
| `GPO-Yazilim-7zip` | Computer Configuration | 7-Zip'i MSI paketiyle (Assigned) tüm client'lara kurar |

**GPO-Wallpaper**
- Ayar yolu: `User Configuration → Policies → Administrative Templates → Desktop → Desktop → Desktop Wallpaper`
- Resim, `\\DC01\Wallpaper` paylaşımına konuldu ve GPO'da UNC yolu verildi (yerel yol client'ta çalışmaz).

**Görsel 12: Wallpaper GPO ayarı**

![12 - Wallpaper GPO ayarı](screenshots/12.png)

**Görsel 13: Client'ta uygulanmış duvar kâğıdı**

![13 - Client'ta uygulanmış duvar kâğıdı](screenshots/13.png)

**GPO-Logon-Mesaji**
- Ayar yolu: `Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Interactive logon: Message title / Message text`
- Bilgisayar ayarı olduğu için client'ın yeniden başlatılmasıyla uygulandı.

**Görsel 14a: Logon mesajı ayarı**

![14a - Logon mesajı ayarı](screenshots/14a.png)

**Görsel 14b: Client'ta çıkan uyarı**

![14b - Client'ta çıkan uyarı](screenshots/14b.png)

**GPO-ControlPanel-Kisit**
- Ayar yolu: `User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings`

**Görsel 15a: Denetim Masası kısıtı ayarı**

![15a - Denetim Masası kısıtı ayarı](screenshots/15a.png)

**Görsel 15b: Client'ta engel mesajı**

![15b - Client'ta engel mesajı](screenshots/15b.png)

**GPO-Yazilim-7zip**
- 7-Zip MSI paketi `\\DC01\Yazilimlar` paylaşımına konuldu.
- Ayar yolu: `Computer Configuration → Policies → Software Settings → Software installation → New → Package` (UNC yolu, **Assigned**).
- Assigned yazılım bilgisayar açılışında kurulduğu için client yeniden başlatıldı.

**Görsel 16a: Yazılım paylaşımı**

![16a - Yazılım paylaşımı](screenshots/16a.png)

**Görsel 16b: Software installation paketi**

![16b - Software installation paketi](screenshots/16b.png)

**Görsel 16c: Client'ta kurulu 7-Zip**

![16c - Client'ta kurulu 7-Zip](screenshots/16c.png)

**GPO bağlama mantığı:** GPO'ları ayar türüne göre ilgili OU'ya bağladım. Kullanıcı ayarları `Sirket\Kullanicilar`, bilgisayar ayarları `Sirket\Bilgisayarlar` hedefli. Böylece kapsam dar kalıyor ve hangi nesneyi neyin etkilediğini takip etmek kolaylaşıyor. (Bir GPO üst OU'ya bağlanırsa alt OU'lara miras geçer.)

### 5. GPO doğrulama
- `gpresult` ile hem kullanıcı hem bilgisayar için uygulanan GPO'lar kontrol edildi.

**Görsel 17a: Kullanıcı GPO'ları**

![17a - Kullanıcı GPO'ları](screenshots/17a.png)

**Görsel 17b: Bilgisayar GPO'ları**

![17b - Bilgisayar GPO'ları](screenshots/17b.png)

### 6. Dosya paylaşımı, izinler ve kota
- `BT-Paylasim` klasörü paylaşıma açıldı. Share izni ve NTFS izni **grup bazlı** (`BT-Ekibi`) verildi. Etkin izin, ikisinin daha kısıtlayıcı olanıdır.
- `BT-Ekibi` üyesi `test.user1` klasöre erişebildi, üye olmayan `test.user2` erişim reddi aldı.
- File Server Resource Manager (FSRM) kuruldu. Yalnızca gerekli rol eklendi.
- `100 MB Limit` şablonundan `BT-Paylasim` klasörüne **100 MB hard quota** tanımlandı (uyarı eşikleri %85, %95, %100).
- 100 MB'ı aşan bir dosya kopyalanmaya çalışıldığında işlem kota tarafından engellendi.

**Görsel 18a: Share izinleri**

![18a - Share izinleri](screenshots/18a.png)

**Görsel 18b: NTFS izinleri**

![18b - NTFS izinleri](screenshots/18b.png)

**Görsel 18c: Yetkisiz kullanıcının erişim reddi**

![18c - Yetkisiz kullanıcının erişim reddi](screenshots/18c.png)

**Görsel 19a: FSRM kotası**

![19a - FSRM kotası](screenshots/19a.png)

**Görsel 19b: Kota aşımı hatası**

![19b - Kota aşımı hatası](screenshots/19b.png)

### 7. PowerShell ile OU, grup ve kullanıcı yönetimi
- Active Directory modülünü kullanarak DC01'de PowerShell ile yeni bir OU, bir güvenlik grubu ve bir kullanıcı oluşturdum, kullanıcıyı gruba ekledim.
- Kullanılan komutlar: `New-ADOrganizationalUnit` (`Muhasebe` OU'su), `New-ADGroup` (`Muhasebe-Ekibi`, Global / Security), `New-ADUser` (`test.user3`), `Add-ADGroupMember`.
- Parola `ConvertTo-SecureString` ile güvenli dizi olarak verildi. OU yolları `$base` ve `$sirket` değişkenlerinde tutuldu.
- Her adımın sonucu `Get-ADOrganizationalUnit`, `Get-ADGroup`, `Get-ADUser` ve `Get-ADGroupMember` ile doğrulandı.

**Görsel ps01: PowerShell ile oluşturulan OU, grup, kullanıcı ve üyelik doğrulaması**

![ps01 - PowerShell ile oluşturulan OU, grup, kullanıcı ve üyelik doğrulaması](screenshots/ps01.png)

## Karşılaştığım Sorunlar ve Çözümleri

**1. Internal Network seçeneği görünmüyordu**
- *Belirti:* VM ayarlarında ağ türü olarak yalnızca NAT ve Bridged Adapter listeleniyordu.
- *Neden:* VirtualBox ayar penceresi Basic modundaydı. Internal Network gibi seçenekler Expert modda açılıyor.
- *Çözüm:* Ayarlarda Expert moda geçip Adapter 1'i `Internal Network` / `labnet` yaptım. İki VM'de ad birebir aynı olmalı.

**2. Windows 10 Home domain'e katılamıyor**
- *Belirti:* Client için ilk olarak Windows 10 Home kurulumuna başlamıştım.
- *Neden:* Home sürümünde domain'e katılma özelliği yok.
- *Çözüm:* Kurulumu iptal edip Windows 10 Pro ile yeniden kurdum.

**3. İki VM birbirine ping atamıyordu**
- *Belirti:* IP ve DNS doğru olduğu halde `ping` "Request timed out" veriyordu.
- *Neden:* Windows Defender Firewall, gelen ICMP echo isteklerini varsayılan olarak engelliyor. Sorun ağ kablolamasında değildi.
- *Çözüm:* Her iki makinede yönetici PowerShell ile gelen ICMPv4'e izin veren bir kural ekledim:
  ```powershell
  New-NetFirewallRule -DisplayName "Allow ICMPv4-In" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
  ```

**4. Kopyala-yapıştır ve dosya sürükle-bırak çalışmıyordu**
- *Belirti:* Host bilgisayardan VM'e ve VM'den host'a `Ctrl + C` / `Ctrl + V` yapılamıyordu, dosya sürükleyip bırakma da çalışmıyordu.
- *Neden:* VM'lere VirtualBox Guest Additions kurulu değildi. Ortak pano ve sürükle-bırak bu bileşene bağlı.
- *Çözüm:* `Devices → Insert Guest Additions CD image…` ile `VBoxWindowsAdditions.exe` kuruldu, VM yeniden başlatıldı. Ardından `Devices → Shared Clipboard → Bidirectional` ve `Devices → Drag and Drop → Bidirectional` seçildi. Her iki sorun da çözüldü.

## Öğrendiklerim
- Kullanıcı ayarları (User Configuration) kullanıcı nesnelerine, bilgisayar ayarları (Computer Configuration) bilgisayar nesnelerine uygulanır. GPO'nun bağlandığı OU'nun doğru seçilmesi önemlidir.
- Client'ın DNS'i DC'yi göstermezse domain'e katılım ve GPO uygulaması çalışmaz.
- Bilgisayar GPO'ları açılışta, kullanıcı GPO'ları oturum açılışında işlenir. Test ederken yeniden başlatma veya oturumu kapatıp açma gerekir.
- GPO ile yazılım dağıtımında MSI'ye UNC yolu verilmelidir, yerel yol client'ta çalışmaz.
- Share izni ile NTFS izni birlikte çalışır, ikisinden kısıtlayıcı olan geçerlidir.
- Gereksiz rol kurmamak (yalnızca FSRM) güvenlik yüzeyini ve kaynak kullanımını azaltır.

## Doğrulama Komutları

```powershell
Get-ADDomain
dcdiag
nslookup lab.local
gpupdate /force
gpresult /r /scope user
gpresult /r /scope computer
gpresult /h rapor.html /f
Get-ADOrganizationalUnit -Filter * | Select Name
Get-ADGroupMember "Muhasebe-Ekibi" | Select Name
```

## Gelecek Adımlar
- **İkinci domain controller ve metadata cleanup:** Bu konuyu daha önce ayrı bir lab oturumunda uygulamalı çalıştım (ikinci DC ekleme, arıza durumunda sistemden kaldırma). Bu repodaki ortamda belgelenmedi; yeniden kurup `repadmin /replsummary` doğrulamasıyla ekran görüntülü olarak buraya eklemeyi planlıyorum.
- FSMO rollerini transfer/seize etmeyi denemek
- PowerShell ile elle çalıştırdığım OU, grup ve kullanıcı komutlarını tekrar çalıştırılabilir bir `.ps1` script dosyasına dönüştürmek
- PowerShell ile elle çalıştırdığım OU, grup ve kullanıcı komutlarını tekrar çalıştırılabilir bir `.ps1` script dosyasına dönüştürmek

## Not
Lab Oracle VirtualBox üzerinde çalışmaktadır. Hyper-V veya VMware gibi tip-1 hypervisor ortamlarında deneyim ayrıca belirtilmedikçe bu repo kapsamında değildir.
