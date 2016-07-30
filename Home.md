#ACTIVE DIRECTORY TEMEL KAVRAMLAR 

##ACTIVE DIRECTORY NEDİR?
Microsoft, Windows NT’nin ardından çıkardığı Windows 2000'le birlikte yeni bir directory sistemi olarak Active Directory sistemini geliştirdi. Active Directory®, network üzerindeki nesneler hakkında bilgileri saklayan ve bu bilgileri kullanıcılar, network yönetimi ve güvenlik için kullanmamazı sağlayan bir servistir. Aktif Dizi bünyesinde kullanıcılar, gruplar ve yapılandırma bilgileri gibi pek çok öğeyi barındır

Aktif Dizin üzerinde tutulan temel nesneler aşağıdaki gibidir:

* Kullanıcılar (kullanıcı hesapları)
* Gruplar (yöneticiler, operatörler, kullanıcı grupları vb.)
* Bilgisayarlar
* Yazıcılar
* Sunucular
* Etki alanları
* Site’lar

##Active Directory ne sağlar?

Active Directory'nin network yönetiminde kullanılan bir yönetim sistemi olduğunu ve network üzerindeki kaynakları (resources) yönettiğinden söz ettik. Örneğin şirket networkü içinde; bir dosyaya erişecek (izinleri olan) kullanıcıların tanımlanması gibi. İzinlerin yanı sıra Active Directory'de önemli şey kimlik denetimi (authentication) işlemidir. Kimlik denetimi sistem giriş ve yapılan işlemleri kullanıcı bazında kısıtlanmasında diğer bir deyişle yalnızca yetkili kullanıcıların network’ü kullanmasını sağlar.

Active Directory’ni sağladıklarını şu şekilde sıralayalım:

* Network'ün domain olarak adlandırılan birimler (alanlar) halinde düzenlenmesini sağlar.
* Kullanıcı ve grupların listesini merkezi olarak tutar.
* Kimlik denetimi (authentication) sağlar: Kullanıcı ve grupların ancak gerekli izinlere sahip olması durumunda kaynaklara erişmesini sağlar.
* Domain içindeki nesnelere, birçok özelliklerinden aranarak bulunmasını sağlar.
* Domainin OU adı verilen alt parçalara bölünmesini sağlar. Daha küçük bu birimler, yönetimin delege edilmesini sağlar.
* Merkezi yönetim
* Ölçeklenebilirlik
* DNS ile entegrasyon
* Politika-tabanlı yönetim
* Multi-master replikasyon
* Esnek kimlik doğrulama ve yetkilendirme
* Diğer dizin servisleriyle birlikte çalışabilme
* İmzalanmış ve şifrelenmiş LDAP trafiği
* Betikler ile yönetim


Active directory bir database olarak gibide düşünülebilir. Active directory tek bir noktadan yönetim olanağı sağlar. Kullanıcıların tek bir oturumla dizin kaynaklarına erişebilmesine imkan verir.

##Active Directory Özellikleri

Active Directory belli özelliklere sahiptir:
Merkezi Veri Depolama: Active Directory’de sistemde yer alan tüm veriler tek bir veritabanında saklanır. (NTDS.DIT). Merkezi bir veritabanı sayesinde kullanıcılar istedikleri nesneye kolayca erişebilirler.
Ölçeklenebilirlik: Active Directory, farklı network gereksinimlerini karşılamak üzere ölçeklenebilme (scalability) yeteneğine sahiptir. Domain, OU ve tree yapıları sayesinde küçük, orta ve büyük ölçekli kurumsal network’lere uygulanabilir.

**Genişletilebilirlik:** Active Directory veritabanının yapısı genişletilebilme özelliğine sahiptir. Belli bir şemaya sahip olan veritabanına ek özellikler eklenebilir.

**Hiyerarşik:** Domain yapısı hiyerarşiktir. Bu aynı zamanda hiyerarşik bir adlandırma sistemini de destekler. DNS domain’leri gibi Internet modeliyle domain’lerin adlandırılmasını sağlar. Fc-holding.com, izmir.fc-holding.com gibi.
Yönetilebilirlik: Active Directory domain’leri sistem yöneticisi tarafından birçok araçla yönetilebilir. Bu işlemler bir yerden ve bir logon ile (single sign on) yapılabilir.

**Domain Name System (DNS) ile entegrasyon:** Active Directory, standart bir bir Internet (TCP/IP) servisi olan DNS ile entegre çalışır. Her ikisi de aynı hiyerarşik adlandırma yapısını kullanır. Özellikle adlandırma (adların çözülmesi) ve içerdiği server kayıtları aracılığıyla serverların bulunması işlemlerinde DNS önemli bir servistir.
Politika-tabanlı yönetim: Kullanıcı ve bilgisayarların bir site, domain ya da OU içerisindeki işlemlerini kısıtlayan merkezi politikalar düzenlenebilir. Böylece kullanıcıların yalnızca izin verilen işlemleri ve bilgisayar ayarların yapması sağlanır.

**Bilginin kopyalanması (replication):** Active Directory bilgilerinin sürekliliğini, hataya dayanıklılığını ve yük dengelemesini sağlamak için gelişmiş bir replikasyon teknolojisine sahiptir. Bu sayede domain controller bilgisayarlar arasında domain nesneleri (veriler) kopyalanır.

**Active Directory sistemi belli teknolojilere dayanır:**
Esnek ve güvenli kimlik doğrulama (yetkilendirme): Active Directory birçok kimlik doğrulama protokolünü kullanır. Kerberos v5, SSL v3 ve TLS v3 sertifikaları bunlardan bazılarıdır.
Güvenlik entegrasyonu: Active Directory, Windows Server 2003 güvenliği ile entegre çalışır. Dizinde yer alan her bir nesne için erişim kontrol edilebilir.

**Diğer dizin servisleriyle birlikte çalışabilme:** Active Directory LDAP v3 ve NSPI üzerine kuruludur. Bu protokolleri kullanan diğer dizin servisleriyle birlikte çalışabilir.
İmzalanmış ve şifrelenmiş LDAP trafiği: Varsayım olarak tüm LDAP trafiği sayısal olarak imzalı (signed) ve şifrelidir (encrypted).

Tek bir noktadan erişim: “Single Sing On”. Tek bir logon ile bütün network’e erişim. Administrator’ün bir yerden yapacağı logon işlemi ile bütün network’ü yönetmesi anlamına gelir.
Delegasyon: OU’lar sayesinde yönetim işlemlerinin bazıları (password değiştirmek, kullanıcı oluşturmak günlük işlemler) yerel birimlerdeki (OU) yetkili bir kullanıcıya devredilebilir.

##Active Directory Destekli Teknolojiler 

Active Directory’nin amacı standart bir sistem yönetimi (network yönetimi) sağlamaktır. Bu amaçla, Active Directory tasarımında belli standartlar söz konusudur.
Active Directory’nin desteklediği teknolojiler şunlardır:

**DHCP**
DHCP (Dynamic Host Configuration Protocol) servisi IP adreslerinin merkezi olarak dağıtılmasını sağlar. DHCP servisi, DNS ile (Dinamik DNS) birlikte Active Directory sistemine destek olur.

**DNS**
DNS (Domain Name System) servisi ise domain adlarının temelini oluşturur. Ayrıca domain controller, üye bilgisayarlar ve client bilgisayarların kayıtları DNS üzerinde tutulur.

**LDAP**
LDAP (Lightweight Directory Access Protocol), endüstri standardı olmuş bir directory erişim protokolüdür. Active Directory bilgilerine erişim sağlar. Active directory "LDAP" uyumlu bir veritabanıdır. Active Directory'nin veritabanı "ntds.dit" dosyasıdır. Active directory kullanılan bir sistemde "ntds.dit" dosyasının yedeğinin alınması gerekmektedir.

**Kerberos v5**
Kerberos v5, domain içinde kimlik doğrulama (authentication) için kullanılan standart bir protokoldür. Kerberos v5 protokolü kullanıcıyı ve network servislerini tanımlar.
Kerberos v5 kimlik doğrulama sistemi network servislerine erişim için ticket bilgisini kullanır. Bu bilgiler şifrelenmiş verilerdir. Kerberos v5 servisinin önemli bir kısmını Key Distribution Center (KDC) oluşturur. KDC, her Domain Controller üzerinde Active Directory servisinin bir parçası olarak çalışarak parolaları ve diğer hesap bilgilerini saklar.

## Active Directory Bilinmesi Gereken Kavramlar

* Organizational unit (Ou) nedir?
* Organizational unit (Ou) domain içerisinde kullanıcı, grup ve bilgisayarların yer aldığı konteynerlardır.
* Organizational unit (Ou)'ların kullanım alanları

1. Yönetimi delege etmek
2. Group policy sayesinde kısıtlamalar yapmak
3. Nesneleri saklamak

**Distinguished name nedir?**
Active directory içindeki her bir nesne kendisini ayırt edecek bir ada sahiptir. Bu ada “distinguished name” denir. Distinguished adlar nesnenin bulunduğu domain'i tanımlar.

**Principal name nedir?**
User principal name kullanıcını logon adı ve domain adından oluşur. Örneğin nedir.com domaini içindeki Eray adlı kullanıcın'ın adı Eray@nedir.com olabilir. User principal name network'e dahil olmak için kullanılanılır.

**Globally unique identifier nedir?**
Wındows 2000 yaratılan her bir nesneye 128-bitlik bir GUID (Globally Unique Identifier) atar. GUID, tek bir tane olduğu garanti edilen 128-bit'lik numaradır. Nesneler oluşturulduğunda atanmış bir GUlD'e sahip olurlar. Nesne yer değiştirmiş de olsa adı da değiştirilse GUID hiç¬bir zaman değiştirilemez. Uygulamalar nesnenin GUlD'ini saklayabilir ve o anki domain bilgisi ne olursa olsun nesneye erişim kesinleşir.

**Kerberos nedir?**
Kerberos domain içinde kimlik doğrulama (authentication) için kullanılan bir kimlik doğrulama protokolüdür.
Active directory kurulumu için gerekli ekipmanlar nelerdir?

1. Ntfs dosya sistemi ile biçimlendirilmiş bir harddisk yada harddisk bölümü,
2. En az 250 Mb boş harddisk alanı,
3. Sunucu işletim sistemi,
4. Administrator kullanıcısının bilgileri,
5. Network kartı,
6. Sabit iç ip adresi.

# ACTIVE DIRECTORY'NIN SIKILAŞTIRILMASI

## Active Directory Kontrol Maddeleri

BT yapılarında büyük oranda kabul görmüş olan Microsoft Active Directory servislerine (Directory Services) yönelik gerçekleştirilen dış ve iç ataklar, büyüyen ve gelişen BT dünyasında popülerliğini korumaya devam ediyor. Şirketlerin kimlik yönetimi ve doğrulama süreçlerinde kritik görevler üstlenen Active Directory servisleri, uzun süredir dış ve iç saldırılara karşı korunması gereken en önemli bileşenlerden biri durumunda.

Aktif Dizin üzerindeki nesnelerin güvenilir bir şekilde yönetilmesi için bir takım kontrol maddeleri bu başlık altında belirtilmiştir. Kontrol maddelerinde ne yapılması gerektiği üzerinde durulmuş olup, nasıl yapılacağı konusu sistem yöneticilerine bırakılmıştır. Kontrol maddelerinde belirtilen nesnelerin otomatik olarak nasıl  tespit edileceği ile ilgili internet üzerinde - başta Powershell olmak üzere - bir çok betik bulunabilir. Ayrıca aşağıdaki maddeleri ve çok daha fazlasını gerçekleştirebilen otomatik denetim araçları da kullanılabilir. 

Denetim sonucunda gerçekleştirilmesi gereken işlemler kurum politikasında belirtilmelidir. Örneğin, uzun süre oturum açmayan kullanıcı hesapları tespit edildikten sonra bu hesaplar belli bir süre boyunca devre dışı bırakılabilir ve bir süre sonra da tamamen silinebilir. Benzer olarak tespit edilen nesnelerin ne zaman, hangi kullanıcı tarafından oluşturulduğu da incelenebilir. 

## Active Directory Kullanıcı Hesapları ile ilgili Kontrol Maddeleri

### 1. Ortak Hesap Kullanan Kullanıcı Hesapları
Ortak hesap kullanımı özellikle yardım masası veya teknik destek gibi vardiyalı çalışan bölümlerde sık karşılaılabilen durumlardandır. Kurum içerisinde ortak kullanılan kullanıcı hesapları tespit edilmelidir. Aksi halde işlemi gerçekleştiren kullanıcının kimliğinin tespit edilmesi kayıdı tutulan başka faktörlerle (IP adresi, çalışılan saat dilimi, …) mümkün olabilmektedir.

### 2. Uzun Süredir Oturum Açmamış Kullanıcı Hesapları
Kurum içerisinde uzun bir süre (3 hafta gibi) oturum açmayan kullanıcı hesapları tespit edilmelidir. Bu süre kurum politikasına göre değişiklik gösterebilir. Tatil izinleri, yurt dışı gezileri gibi durumlar göz önüne alınarak bu süre ve kapsam belirlenmelidir.

### 3. Parolasını Hiç Değiştirmemiş Olan Kullanıcı Hesapları
Bir çok kurumda bir kullanıcı hesabı oluşturulurken standart bir parola ile oluşturulurlar. Bu parola o hesabın sahibi olan kullanıcı tarafından ilk oturumda değiştirilmesi gerekmektedir. Parolasını hiç değiştirmemiş olan kullanıcı hesapları tespit edilmelidir.

### 4. Uzun Süredir Parolasını Değiştirmeyen Kullanıcı Hesapları
Kurum politikasına uygun olacak şekilde kurum içerisinde bir parola politikası oluşturulmalı ve uygulanmalıdır. Parola politikasında parola değiştirme süresi için uygun bir değer verilmelidir. Belirlenen süre boyunca parolasını değiştirmeyen kullanıcı hesapları tespit edilmelidir. Uzun süredir parolasını değiştirmeyen ve parolası saldırganlar tarafından bir şekilde ele geçirilmiş olan bu kullanıcı hesapları etki alanına karşı gerçekleştirilebilecek sonraki saldırılarda kullanılabilmektedir.

### 5. Parolasını Değiştiremeyen Kullanıcı Hesapları
Uygulama/servis kullanıcıları veya belirli sebeplerle bazı kullanıcı hesaplarının parolalarının değiştirilmemesi gerekebilmektedir. Parolasını değiştiremeyen kullanıcı hesapları tespit edilmelidir.

### 6. Parola Değiştirmesi Zorunlu Olmayan Kullanıcı Hesapları
Başta uygulama ve servis kullanıcı hesapları olmak üzere, parola politikasına rağmen parola değiştirmesi zorunlu olmayan kullanıcı hesapları tespit edilmelidir. 

### 7. Parolası Sona Ermeyen Kullanıcı Hesapları
Parola politikasına rağmen parolası sona ermeyen kullanıcı hesapları tespit edilmelidir. Özellikle uygulama ve servis kullanıcı hesaplarında görülen bu durum saldırı yüzeyini arttırmaktadır.

### 8. Parolası Olmayan Kullanıcı Hesapları
Parola politikası sebebiyle, kurumlarda çok sık karşılaşılan bir durum olmasa da, parolası boş olan kullanıcı hesaplarının varlığı tespit edilmelidir.

### 9. Parolası Olmak Zorunda Olmayan Kullanıcı Hesapları
Önceki kontrol maddesine benzer olarak, parolası olmak zorunda olmayan kullanıcı hesapları tespit edilmelidir.

### 10. Süresi Geçmiş Kullanıcı Hesapları
Kurum politikası gereği bazı kullanıcı hesapları (danışman, sistem destek, stajyer vs) süreli olarak oluşturulabilmektedir. Bu süre sonrasında bu hesaplar ile işlem yapılamamaktadır. Kurumda süresi geçmiş olan (expire) kullanıcı hesapları tespit edilmelidir.

### 11. İşten Ayrılmış Kullanıcı Hesapları
Kurumların çoğunda merkezi kimlik yönetimi henüz tam anlamıyla aktif bir şekilde kullanılmamaktadır. İşten ayrılmış olan kullanıcı hesabı ile gerçekleştirilebilecek işlemler sonucunda  kurum ve kurum çalışanları zor durumda kalabilmektedir. Bu sebeple, kurum ile ilişkisi kesilen kullanıcı hesapları tespit edilmelidir. Bunun yanında yetkilendirme işlemleri için kullanıcıdan bağımsız tasarımların kullanılması güvenliği arttırmaktadır.

### 12. Kurum Personeli Olmayan Kullanıcı Hesapları
Danışmanlık, sistem destek, stajyerlik gibi sebeplerle etki alanında oluşturulan kullanıcı hesapları tespit edilmelidir. Bu hesaplar oluşturulurken süreli bir şekilde oluşturulması tavsiye edilmektedir. Ayrıca bu hesaplar için özel yapısal birimlerin (OU) oluşturulması ve bu OU altındaki nesnelere sıkılaştırılmış grup ilkelerinin uygulanması tavsiye edilmektedir.

### 13. Users” Konteynırında Bulunan Kullanıcı Hesapları
Bir kullanıcı oluşturulduğunda varsayılan olarak “Users” adlı verilen konteynır altında oluşmaktadır. Bir konteynır içerisindeki nesnelere varsayılan grup ilkeleri uygulandığı için “Users” altında kullanıcı hesabının bulunması kontrol eksiliğine sebep olmaktadır. Bu sebeple, “Users” konteynırında bulunan kullanıcı hesapları tespit edilmelidir. Etki alanına yeni eklenen kullanıcı hesapları üzerindeki denetimleri arttırmak için ve etki alanına eklenen ancak henüz faal olmayan nesneleri daha iyi takip edebilmek için; bu hesapların sıkılaştırılmış bir OU altında oluşturulması tavsiye edilmektedir. Kullanıcı hesabı ile işlem yapıldıktan ve grup ilkesi alındıktan sonra ilgili OU altına eklenmesi güvenliği arttırmaktadır. 

### 14. Dial-in Bağlantı Hakkı Olan Kullanıcı Hesapları
Dial-in bağlantı hakkı olan kullanıcılar tespit edilmelidir. Uzak erişimler için dial-in bağlantı yerine kurum ihtiyacına daha güvenilir bir şekilde vap verecek yöntemler (SSL VPN gibi) tercih edilmelidir.

### 15. Gereksiz Tanımlama Bilgisine Sahip Olan Kullanıcı Hesapları
Kullanıcı hesaplarına ait bir çok bilgi, herhangi bir kullanıcı tarafından elde edilebilmektedir. Etki alanına gerçekleştirilen saldırılarda da bu bilgiler kullanılmaktadır. Kullanıcı hesaplarına ait gereksiz bilgilerin Aktif Dizin üzerinde saklanmaması tavsiye edilmektedir.

### 16. Eksik Tanımlama Bilgisine Sahip Olan Kullanıcı Hesapları
Denetim yönü ile ele alındığında, kurum politikası ile belirlenmiş tanımlamalar her kullanıcı hesabında bulunmalı, standart tanmları bulunmayan kullanıcı hesapları tespit edilmelidir.

### 17. İsimlendirme Standardına Uymayan Kullanıcı Hesapları
Kurum politikası gereği kullanıcı hesaplarının nasıl oluşturulacağı belirlenmelidir. Sicil numarasının kullanılması (36146), personelin ad ve soyadının farklı şekillerde kullanılması (remzi.karadayioglu, rkaradayioglu, r.karadayioglu, karadayioglu.remzi,…) bir standart olarak belirlenmelidir. Bunun yanında aynı isim ve soyisme, iki ve daha fazla isme veya soyisme sahip personel için de standartın oluşturulması tavsiye edilmektedir. Belirlenen isimlendirme standardına uymayan kullanıcı hesapları tespit edilmelidir.

### 18. Kritik Gruplara Üye Olan Ortak Kullanılan Kullanıcı Hesapları
Etki alanında bazı grupların yetkileri diğerlerinden daha fazla öneme sahip olmaktadır. Bu gruplardan bazıları yerleşik (built-in) gruplar (Domain Admins, Enterprise Admins, …) olablildiği gibi, bazı gruplar (Oracle Admins, Microsoft Sistem Yöneticileri, Aktif Cihaz Yönetim Grubu,… ) ise daha sonradan oluşturulmuş olabilir. Etki alanında kritik yetkilere sahip olan gruplar belirlenmeli ve bu gruplara üye olan kullanıcı hesapları tespit edilmelidir.

### 19. Hiçbir Gruba Üye Olmayan Kullanıcı Hesapları
Grup üyeliği bulunmayan kullanıcı hesapları tespit edilmelidir. 

### 20. Üyesi Olmayan Gruplar
İçerisinde hiçbir üyesi olmayan, boş gruplar tespit edilmelidir. 

### 21. İsimlendirme Standardına Uymayan Gruplar
Kullanıcı hesaplarında olduğu gibi, kurum tarafından oluşturulmuş olan isimlendirme standardına uygulan gruplar tespit edilmelidir.

### 22. Kritik Grupların Yetkilendirmeleri
Etki alanında kullanıcı yerine, grup ve rol bazlı bir yetkilendirme yapılması gerektiği daha önceden belirtilmişti. Bu grupların etki alanındaki yetkileri tespit edilmelidir.

### 23. Uzun Süredir Kullanılmayan Bilgisayar Hesapları
Kullanıcı hesaplarında olduğu gibi, uzun süredir kullanılmayan bilgisayar hesapları tespit edilmelidir.

### 24. Adı Standarta Uymayan Bilgisayar Hesapları
Kullanıcı hesaplarında ve gruplarda olduğu gibi, kurum tarafından oluşturulmuş olan isimlendirme standardına uygulan gruplar tespit edilmelidir.

### 25. Devre Dışı Bırakılmış Bilgisayar Hesapları
Kullanıcı hesaplarında olduğu gibi, devre dışı (disabled) bırakılmış olan bilgisayar hesapları tespit edilmelidir.

### 26. “Computers” Konteynırında Bulunan Bilgisayar Hesapları
“Users” konteynırında bulunan kullanıcı hesaplarında olduğu gibi, “Computers” konteynırında bulunan bilgisayar hesapları tespit edilmelidir.

### 27. İçerisinde Nesne Bulunmayan Yapısal Birimler
Gruplarda olduğu gibi, içerisinde hiçbir üyesi olmayan, boş yapısal birimler (OU) tespit edilmelidir. 

### 28. Adı Standarta Uymayan Yapısal Birimler
Kullanıcı ve bilgisayar hesaplarında, gruplarda olduğu gibi, kurum tarafından oluşturulmuş olan isimlendirme standardına uygulan gruplar tespit edilmelidir.

### 29. Site İçerisinde Belirtilmemiş Olan Yerel Ağlar
Site, birbiri ile ağ iletişimi kuvvetli olan fiziksel yapılardır. Site, ağın hızına ve trafik kapasitesine göre tasarlanır. Özellikle oturum açma ve replikasyon işlemlerinin daha hızlı gerçekleşebilmesi için Site yapısının iyi tasarlanması gerekmektedir. Bir Site içerisinde bir veya daha fazla alt ağ (subnet) bulunabilmektedir. Böylece bir kullanıcı aynı site içerisinde bulunduğu etki alanı denetleyicisini (DC) kullanarak kimlik doğrulatır. Benzer olarak bir etki alanı denetleyicisi aynı site içerisindeki bir etki alanı denetleyicisi ile replikasyon işlemini gerçekleştirmek için oluşturulan Site ve Subnet bilgilerini kullanılır. Aynı site içerisinde etki alanı denetleyicisi bulunamazsa, farklı site üzerindeki etki alanı denetleyicisi arayışında bulunulur.Kurum içerisindeki her bir yerel ağ (LAN), içerisinde etki alanı denetleyicisi bulundurmasa dahi, Aktif Dizin üzerinde tanımlanması tavsiye edilmektedir. Bu sebeple, Site içerisinde belirtilmemiş yerel ağlar tespit edilmelidir. 

### 30. DNS Üzerinde Kaydedilmemiş Yerel Ağlar
Alan Adı Sistemi (Domain Name System - DNS); ağdaki bilgisayarları ve ağ hizmetlerini adlandırmak için kullanılan bir sistemdir. DNS, Aktif Dizin yapısı için zorunlu bir roldür. Microsoft ortamlarında, istemciler ağdaki etki alanı denetleyicilerinin ve diğer servis sunucularının yerlerini DNS kullanarak tespit ederler. Eğer DNS üzerinde bir problem oluşursa, erişimlerde problem yaşanacaktır. Aktif Dizin ile entegre olarak oluşturulan Microsoft DNS üzerinde tüm yerel ağlara ait kayıtların bulunması tavsiye edilmektedir. Bu sebeple, DNS üzerinde kayıtlı olmayan kuruma ait yerel ağlar tespit edilmelidir.






