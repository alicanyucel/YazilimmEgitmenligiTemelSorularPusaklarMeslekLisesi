# Yazilim Egitmenligi Temel Sorular Pursaklar Meslek Lisesi
🔵 1. C# ve .NET Soruları
Soru	Kısa cevap
1. .NET nedir?	Microsoft'un uygulama geliştirme platformudur.
2. C# nedir?	.NET üzerinde yaygın kullanılan, nesne yönelimli bir programlama dilidir.
3. .NET Framework ile modern .NET farkı?	.NET Framework ağırlıklı olarak Windows odaklıdır. Modern .NET çapraz platformdur.
4. OOP'nin dört temel prensibi?	Encapsulation, Inheritance, Polymorphism, Abstraction.
5. Interface nedir?	Sınıfların uygulayacağı sözleşmeyi tanımlar.
6. Abstract class nedir?	Ortak davranışların ve soyut üyelerin tanımlanabildiği temel sınıftır.
7. Interface ile abstract class farkı?	Interface sözleşme odaklıdır. Abstract class ortak durum ve davranış da taşıyabilir.
8. Async/await nedir?	Asenkron işlemleri daha okunabilir biçimde yönetmeyi sağlar.
9. Task nedir?	Asenkron işlemi ve varsa sonucunu temsil eder.
10. LINQ nedir?	Koleksiyonlar ve veri kaynakları üzerinde sorgulama yapmayı sağlar.
11. IEnumerable ile IQueryable farkı?	IQueryable sorgunun veri kaynağında yürütülmesini destekler. IEnumerable ise öğeler üzerinde yineleme sağlar.
12. SOLID nedir?	Bakımı ve genişletilmesi kolay yazılım tasarımı için beş ilkedir.

Özellikle hazırlanmanı önerdiğim konular:

Interface ve abstract class
SOLID
Dependency Injection
Asenkron programlama
Generic yapılar
Exception handling
🟣 2. ASP.NET Core Web API Soruları
Soru	Kısa cevap
13. Web API nedir?	HTTP üzerinden istemcilere veri ve işlev sunan arayüzdür.
14. REST nedir?	Kaynak odaklı API tasarım yaklaşımıdır.
15. GET ve POST farkı?	GET veri okumak, POST genellikle kaynak oluşturmak veya işlem gerçekleştirmek için kullanılır.
16. PUT ve PATCH farkı?	PUT kaynağın temsilini değiştirmek, PATCH kısmi güncelleme yapmak için kullanılır.
17. Middleware nedir?	HTTP istek ve yanıt hattında çalışan yazılım bileşenidir.
18. Dependency Injection nedir?	Bağımlılıkların sınıf içinde oluşturulmak yerine dışarıdan sağlanmasıdır.
19. Singleton, Scoped, Transient nedir?	Servislerin yaşam süresini belirleyen üç farklı kayıt türüdür.
20. JWT nedir?	Taraflar arasında imzalı bilgilerin taşınmasını sağlayan token biçimidir.
21. Authentication ve Authorization farkı?	Kimlik doğrulama ve yetkilendirme işlemleridir.
22. CORS nedir?	Tarayıcıların farklı origin'lere erişimini düzenleyen mekanizmadır.
23. DTO neden kullanılır?	API üzerinden taşınan veriyi kontrol etmek ve katmanlar arası bağımlılığı azaltmak için.
24. Clean Architecture nedir?	İş kurallarını dış teknolojilerden bağımsız tutmayı hedefleyen mimari yaklaşımdır.
25. CQRS nedir?	Okuma ve yazma işlemlerini ayrı modellerle ele alma yaklaşımıdır.

Microsoft'un ASP.NET Core belgelerinde DI, middleware ve API mimarisi temel konular arasında yer alıyor.

Özellikle şu soruya hazırlan:

Scoped, Singleton ve Transient arasındaki farkı örnekle anlatır mısınız?

Singleton: Uygulamanın servis sağlayıcısı kapsamında tek örnek.
Scoped: Web uygulamalarında genellikle her HTTP isteği için ayrı örnek.
Transient: Her çözümleme sırasında yeni örnek.

Bunu bir öğrenciye günlük yaşamdan örnek vererek anlatabilirsen eğitmenlik açısından da iyi bir gösterim olur.

🟢 3. Entity Framework Core ve SQL Soruları
Entity Framework Core nedir?

Code First ve Database First farkı nedir?

DbContext nedir?

DbSet nedir?

Migration nedir?

AsNoTracking ne işe yarar?

Include ile ilişkili veriler nasıl çekilir?

Lazy Loading ve Eager Loading farkı nedir?

Primary Key ve Foreign Key nedir?

INNER JOIN ile LEFT JOIN farkı nedir?

Index nedir? Performansı nasıl etkiler?

Transaction nedir?

SQL Injection nasıl önlenir?

EF Core'da migration, change tracking ve sorgulama mekanizmaları önemli başlıklardır.

🔴 4. Angular Soruları

Sen Angular 22 kullandığın için modern Angular konularını da çalışmanı öneriyorum.

Soru	Kısa cevap
39. Angular nedir?	TypeScript tabanlı bir web uygulama framework'üdür.
40. Component nedir?	Arayüzün belirli bölümünü ve davranışını kapsayan yapıdır.
41. Service nedir?	Tekrar kullanılabilir iş mantığını ve veri erişimini barındırabilir.
42. Dependency Injection nedir?	Servisleri ihtiyaç duyan sınıflara sağlamaya yarar.
43. Observable nedir?	Zaman içinde veri akışlarını temsil eder.
44. Promise ve Observable farkı?	Promise tek bir sonuç üretir. Observable birden fazla değer yayabilir.
45. RxJS nedir?	Reaktif programlama için kullanılan kütüphanedir.
46. Subject ve BehaviorSubject farkı?	BehaviorSubject mevcut değeri tutar ve yeni abonelere sunar.
47. Routing nedir?	Uygulama içindeki sayfalar arasında gezinmeyi yönetir.
48. Lazy Loading nedir?	Gerekli kodun ihtiyaç duyulduğunda yüklenmesidir.
49. Reactive Forms nedir?	Form durumunun ve doğrulamanın model üzerinden yönetilmesidir.
50. Angular Signals nedir?	Reaktif durum yönetimi sağlayan mekanizmadır.
51. Standalone Component nedir?	NgModule tanımlaması gerektirmeden kullanılabilen bileşendir.
52. Angular HTTP Interceptor nedir?	HTTP isteklerini ve yanıtlarını merkezi olarak işlemek için kullanılır.

Angular'ın resmî belgelerinde component, signals, dependency injection, routing ve forms konuları temel özellikler arasında yer alıyor.

🟠 5. Yazılım Eğitmenliği İçin Sorulabilecek Sorular

Bence burası teknik konular kadar önemli.

53. Hiç yazılım bilmeyen bir öğrenciye C# nasıl öğretirsiniz?

Örnek cevap:

"Önce algoritmik düşünme becerisini kazandırırım. Değişkenler, koşullar ve döngülerle başlarım. Sonrasında metotlar ve nesne yönelimli programlamaya geçerim. Her konudan sonra küçük uygulamalar yaptırırım."

54. Öğrenci konuyu anlamazsa ne yaparsınız?

"Konuyu farklı örneklerle tekrar anlatırım. Öğrencinin tam olarak hangi noktada zorlandığını belirler, konuyu daha küçük parçalara ayırırım."

55. Sınıfta farklı seviyelerde öğrenciler varsa nasıl ilerlersiniz?

"Ortak temel kazanımları belirlerim. Daha hızlı ilerleyen öğrencilere ek görevler vererek diğer öğrencilerin geride kalmasını önlemeye çalışırım."

56. Sıfırdan Full Stack eğitim programı hazırlasanız nasıl ilerlersiniz?

Ben şu programı önerirdim:

Algoritma ve programlamaya giriş
C# temelleri
OOP ve SOLID
SQL Server
Entity Framework Core
ASP.NET Core Web API
HTML, CSS, JavaScript
TypeScript
Angular
JWT ile kimlik doğrulama
.NET + Angular entegrasyonu
Bitirme projesi
57. Öğrencilerin başarısını nasıl ölçersiniz?

"Cevapları ezberlemelerine değil, öğrendiklerini bir projede uygulayabilmelerine bakarım. Küçük ödevler, kod incelemeleri ve uygulamalı değerlendirmeler yaparım."
