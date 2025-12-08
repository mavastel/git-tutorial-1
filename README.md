# GİT VERSİON CONTROL SYSTEM
## GİT CİHAZ KONFİGÜRASYONU( cihaz başına bir kere yapılır)

> git config --global user.name " Ad Soyad"


# bir projeye git sistemini dahil etmek

# projede git ekosistemi başlatır, proje başına 1 kez yürütülür.

>git init 

## GİT DOSYA DURUMLARI 
>Untracked
Takip edilmeyen dosya anlamına gelir, yapılan commitlerde(sürümlerde) bu dosya bulunmayacak 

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

