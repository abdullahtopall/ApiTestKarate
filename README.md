# ApiTestKarate

Bu proje, **Karate DSL** kullanılarak API test otomasyonu yapmak amacıyla oluşturulmuştur.  
Karate; REST API testlerini sade, okunabilir ve güçlü hale getiren bir test framework’üdür.

---

## Proje Amacı

Bu repository aşağıdaki amaçlarla hazırlanmıştır:

- REST API endpoint’lerini test etmek
- Karate DSL ile BDD (Given / When / Then) yaklaşımını kullanmak
- Otomatik ve sürdürülebilir API testleri yazmak
- Maven tabanlı bir test altyapısı oluşturmak

---

## Kullanılan Teknolojiler

- Java
- Maven
- Karate DSL
- JUnit

---

## Proje Yapısı

ApiTestKarate  
├── src  
│   └── test  
│       ├── java  
│       │   └── Runner sınıfları  
│       └── resources  
│           └── feature dosyaları  
├── pom.xml  
└── README.md

---

## Gereksinimler

Projeyi çalıştırabilmek için aşağıdakiler gereklidir:

- Java 11 veya üzeri
- Maven
- Bir IDE (IntelliJ IDEA, Eclipse veya VS Code)

---

## Kurulum

Repository’yi klonlayın:

git clone https://github.com/abdullahtopall/ApiTestKarate.git

Proje dizinine girin:

cd ApiTestKarate

---

## Testleri Çalıştırma

Tüm testleri çalıştırmak için:

mvn clean test

Belirli bir test runner çalıştırmak için:

mvn test -Dtest=RunnerClassName

---

## Karate Test Yapısı

Testler `.feature` dosyaları içinde yazılmıştır.  
Karate DSL, API isteklerini ve doğrulamaları Gherkin syntax kullanarak yazmaya olanak tanır.

Test senaryolarında genellikle:

- HTTP status kontrolü
- Response body doğrulamaları
- JSON alan kontrolleri

bulunmaktadır.

---

## Raporlama

Test çalıştırmaları sonrasında otomatik olarak raporlar oluşturulur.  
Raporlara aşağıdaki dizinden erişilebilir:

target/surefire-reports

---

## Avantajlar

- Ek framework ihtiyacı yoktur
- JSON ve XML için güçlü doğrulama desteği
- Okunabilir ve sade test senaryoları
- Parallel test çalıştırma imkanı

---

## Kaynaklar

Karate Resmi Dokümantasyon  
https://docs.karatelabs.io

Karate GitHub Repository  
https://github.com/karatelabs/karate

---

## Lisans

Bu proje MIT lisansı ile lisanslanmıştır.
