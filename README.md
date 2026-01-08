# GİT VERSİON CONTROL SYSTEM
## GİT CİHAZ KONFİGÜRASYONU( cihaz başına bir kere yapılır)

> git config --global user.name " Ad Soyad"


# bir projeye git sistemini dahil etmek

# projede git ekosistemi başlatır, proje başına 1 kez yürütülür.

>git init 

## GİT DOSYA DURUMLARI 

> U-Untracked (Değişiklik takip edilmiyor)

Takip edilmeyen dosya anlamına gelir, yapılan commitlerde(sürümlerde) bu dosya bulunmayacak 


>A- Index Added (Değişiklik takipte)

Bu dosyada yapılan değişikler şuan takibe alındı ve bir sonraki committe yüklenmiş olacak.


>M-modified ( öNCEDEN TAKİP EDİLDİ AMA GÜNCELLENDİ)

Bu dosya önceki committe mevcuttu fakat şuan içinde önceki commitlerde olmayan bazı değişiklikler var.



## GİT İLE DOSYALARI TAKİP ETMEK
>git add dosya.html
dosyaların hepsini takip etmek için nokta
>git add .
dersek proje içindeki tüm dosyaları takip eder.

## TAKİP EDİLEN DOSYALARDAN BİR SÜRÜM OLUŞTURMAK 
commit = sürüm ; her bir commit, projenin bir versiyonudur.
her bir commit, o anki sürümünde olan değişikleri temsil eden mesaja ihtiyacı olur.

> git commit -m "mesaj"
> git commit -m "first commit"
> git commit -m "style.css animasyon eklendi"

## ANLIK GİT DURUMUNU GÖRME

> git status


## COMMİT TARİHÇESİNİ GÖRME

>git log






<!-- * ORTA SEVİYE KOMUTLAR -->

Öncelikle gidilecek commit in ID sine ihtiyaç var.

>git log

ile önceki commitleri görüp istediğimiz ID leri kopyalarız.

Ardından bu commitlere geri dönmek için
> git checkout commit-id

<!-- ! git log yapınca çıkanlardan sonra bir şeyler yazdırmıyor end RETURN falan yazılıyorsa q yap!!!!!!!!!!!!! -->


Geri döndüğümüz comiti beğenirsek bu commitin kodlarıula yeniden commit alıyoruz.Bu sayede en son sürüm eski sürüm oluyor. 

Eğer beğenmezsek

> git revert commid-id

hangi branch te çalışıyorsak onun adını gireriz.

en sona dönmek istiyorsak
> git checkout master


<!-- !.................... -->
## YENİ BİR DAL AÇMAK (BRANCH)



## geri dödüğümüz commiti beğenmezsek bu commitin ID sini kullanarak
 > git reset --hard commit-ıd
 
 kullanırken dikkatli olmak lazım çünkü kendinden sonraki bütün sürümleri siler!!!!!!!!!