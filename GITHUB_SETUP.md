# GitHub-ийг SSH түлхүүрээр тохируулж, сангаа Desktop руу clone хийх

[English](GITHUB_SETUP.en.md) · [Курсийн заавар](README.md)

Энэ заавар тэгээс эхэлнэ. Та GitHub бүртгэл үүсгэж, өөрийн Mac дээр SSH түлхүүр үүсгэж, нийтийн түлхүүрээ GitHub-д нэмж, холболтоо шалгаад, репозиторио Desktop дээрх хавтас руу clone хийнэ. GitHub CLI (`gh`) эсвэл нэмэлт програм суулгах шаардлагагүй. Бүгд macOS дээр бэлэн байдаг **Terminal**, `ssh-keygen`, `ssh`, `git` гэсэн хэрэгслүүдээр хийгдэнэ.

## 1. GitHub бүртгэл үүсгэх

1. Хөтчөөс [github.com/signup](https://github.com/signup) хаягийг нээгээрэй. Бүртгэлтэй бол [нэвтэрч](https://github.com/login), 2-р хэсэг рүү ороорой.
2. Өөрийн ашигладаг имэйл хаяг, хэрэглэгчийн нэр, давтагдашгүй нууц үгээ оруулаарай. Хэрэглэгчийн нэр таны GitHub профайл дээр харагдана.
3. GitHub-ийн дэлгэц дээрх баталгаажуулах алхмуудыг хийгээрэй. Имэйлээр баталгаажуулах захиа эсвэл код ирвэл GitHub дээрх зааврыг дагаарай. Захиа ирэхгүй бол спам хавтсаа шалгаарай.
4. GitHub-д нэвтэрсний дараа баруун дээд булан дахь профайлын зургаа дараад **Your profile**-ийг сонгоорой. Багш асуувал хэрэглэгчийн нэр эсвэл профайлын холбоосоо өгч болно. Нууц үг, баталгаажуулах код, хандалтын токеноо хэнд ч бүү өгөөрэй.

## 2. Багшийн өгсөн репозиторийг нээх

1. GitHub-д нэвтэрсэн үедээ багшийн өгсөн холбоосыг нээгээрэй. Хувийн репозиторийн урилга ирсэн бол эхлээд **Accept invitation** дээр дараарай.
2. Багш танд ажиллах хувийн репозитори бэлдэж өгсөн бол тэр репозиторийг шууд ашиглаарай. Багш тухайн репозиторийг форк хийхийг хүссэн үед л 3-р хэсгийг дагаарай.

### Багш форк хийхийг хүссэн үед л (эс бол 4-р хэсэг рүү ор)

Форк гэдэг нь GitHub дээр эх репозитортой холбоотой өөрийн хуулбарыг үүсгэхийг хэлнэ.

1. Репозиторийн хуудсын баруун дээд хэсэгт **Fork** дээр дараарай.
2. **Owner** хэсэгт багш өөрөөр заагаагүй бол өөрийн GitHub бүртгэлийг сонгоорой. Репозиторийн нэр болон **Copy the DEFAULT branch only** тохиргоог багш өөрөөр заагаагүй бол хэвээр үлдээгээрэй.
3. **Create fork** дээр дараарай.
4. Шинэ хуудсын дээд хэсэгт сонгосон эзэмшигчийн нэр болон **forked from** гэсэн эх репозиторийн мэдээлэл байгааг шалгаарай. Багш асуувал форкын холбоосоо хуваалцаарай.

**Холбоос нээгдэхгүй эсвэл Fork товч харагдахгүй бол** зөв бүртгэлээр нэвтэрсэн эсэх, урилгаа зөвшөөрсөн эсэхээ шалгаарай. Хувийн репозиторийг форк хийхийг байгууллагын тохиргоогоор хязгаарласан байж болно. Багшаасаа холбоос болон зөвшөөрлөө шалгуулж, аль репозиторт ажиллахаа тодруулаарай.

## 3. SSH түлхүүрийн хос гэж юу вэ?

SSH түлхүүр нь хос файл байдаг:

- **Хувийн түлхүүр** (`~/.ssh/id_ed25519`): зөвхөн таны Mac дээр үлдэнэ. Хэзээ ч хуулж, илгээж, хэнд ч бүү өг. Компьютер таныг таниулахдаа үүнийг ашиглана.
- **Нийтийн түлхүүр** (`~/.ssh/id_ed25519.pub`): GitHub-д өгч болно. Үүнийг GitHub бүртгэлдээ нэг удаа нэмнэ. GitHub үүгээр таны Mac-ийг танина.

Нийтийн түлхүүрээ нэмсний дараа Terminal GitHub-тай холбогдохдоо таны GitHub нууц үгийг удаа дараа асуухгүй.

## 4. Terminal дээр SSH түлхүүр үүсгэх

1. `⌘ Space` дараад `Terminal` гэж бичээд Return дар. Цонх нээгдээд `yourname@MacBook ~ %` шиг мөр гарна. Командыг зөвхөн `%` тэмдгийн дараа бичнэ.
2. Desktop дээрх ажлын хавтас руугаа ор. Байхгүй бол үүсгэ:

   ```bash
   mkdir -p ~/Desktop/student_exercises/vip_fullstack
   cd ~/Desktop/student_exercises/vip_fullstack
   pwd
   ```

   `pwd` нь `/Desktop/student_exercises/vip_fullstack` гэж төгссөн байх ёстой.
3. Түлхүүр үүсгэ. Имэйлийг өөрийн GitHub бүртгэлийн имэйлээр соль:

   ```bash
   ssh-keygen -t ed25519 -C "tanii.email@example.com"
   ```

4. Гарч ирэх асуултуудад ингэж хариул:

   - `Enter file in which to save the key (/Users/you/.ssh/id_ed25519):` → **Return** дар. Анхны байршлыг ашиглана.
   - Түлхүүр аль хэдийн байгаа гээд дарж бичих эсэхийг асуувал `n` гэж бичээд Return дар. Хуучны түлхүүрээ үлдээгээд 5-р хэсэг рүү ор.
   - `Enter passphrase (empty for no passphrase):` → нэвтрэх нууц үг хүсэхгүй бол **Return** дар. Нууц үг бичих бол дэлгэц дээр тэмдэгт харагдахгүй тул санаж үлд. Хоёр удаа Return дарж хоосон үлдээж ч болно.
   - `Enter same passphrase again:` → мөн **Return** дар.
5. `Your identification has been saved in /Users/you/.ssh/id_ed25519` гэж бичээстэй, санамсаргүй зураас бүхий дөрвөлжин гарч ирвэл түлхүүр үүссэн. `.pub` файл нь таны нийтийн түлхүүр.

## 5. Нийтийн түлхүүрээ хуулах

1. Нийтийн түлхүүрээ хэвлэ:

   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

2. Terminal `ssh-ed25519` гэж эхэлсэн, төгсгөлдөө имэйлтэй нэг урт мөрийг харуулна. Тэр мөрийг бүтнээр нь сонгоод `⌘C` дарж хуул.
3. `cat ~/.ssh/id_ed25519` (`.pub`-гүйгээр) командыг **бүү** ажиллуул. Тэр нь хувийн түлхүүр бөгөөд нууц хэвээр үлдэх ёстой.

## 6. Нийтийн түлхүүрийг GitHub-д нэмэх

1. Хөтчөөр [github.com](https://github.com/) нээж, нэвтэр.
2. Баруун дээд булан дахь профайлын зургаа дараад **Settings**-ийг сонго.
3. Зүүн талын цэснээс **SSH and GPG keys**-ийг сонго.
4. **New SSH key** дээр дар.
5. **Title**: `My Mac` (эсвэл компьютерийнхээ нэр) гэж бич.
6. **Key type**: **Authentication Key** хэвээр үлдээ.
7. **Key**: хуулсан мөрөө буулга. `ssh-ed25519` гэж эхэлсэн байх ёстой. Зэрэгцээ зай, нэмэлт мөр бүү оруул.
8. **Add SSH key** дээр дар. GitHub нууц үг эсвэл хоёр шаттай кодыг асуувал баталгаажуул.
9. GitHub **SSH keys** хэсэгт таны түлхүүрийг жагсааж харуулна.

## 7. Холболтоо шалгах

1. Terminal дээр ажиллуул:

   ```bash
   ssh -T git@github.com
   ```

2. Анх удаа Terminal ингэж асууна:

   ```text
   Are you sure you want to continue connecting (yes/no/[fingerprint])?
   ```

   `yes` гэж бичээд Return дар.

3. Амжилттай бол:

   ```text
   Hi yourusername! You've successfully authenticated, but GitHub does not provide shell access.
   ```

   Энэ мессеж хэвийн. Таны түлхүүр ажиллаж байна гэсэн үг.

4. `Permission denied (publickey)` гарвал GitHub түлхүүрийг хүлээж аваагүй. 5, 6-р хэсгийг давтаж, `.pub` мөрийг бүтнээр нь буулгасан эсэхээ шалга.

## 8. Репозиторио Desktop руу clone хийх

1. GitHub дээр өөрийн өгөгдсөн репозиторийг нээ. Багш форк өгсөн бол өөрийн форкоо нээ.
2. Ногоон **Code** товч дээр дараад **SSH** табыг сонгоод хаягийг нь хуул. Starter сангийн хаяг `git@github.com:iCode-Academy/vip-fullstack-starter.git` байна. Хэрэв fork хийсэн бол өөрийн fork-оо нээж, `iCode-Academy` оронд өөрийн GitHub нэрийг бич: `git@github.com:YOUR-GITHUB-USERNAME/vip-fullstack-starter.git`.
3. Terminal дээр дараах мөрүүдийг нэг нэгээр нь ажиллуул:

   ```bash
   cd ~/Desktop/student_exercises/vip_fullstack
   git clone git@github.com:iCode-Academy/vip-fullstack-starter.git
   cd vip-fullstack-starter
   pwd
   git remote -v
   ls
   ```

   - `pwd` нь `/Desktop/student_exercises/vip_fullstack/vip-fullstack-starter` гэж төгссөн байх ёстой.
   - `git remote -v` нь `origin` гэсэн нэрээр `git@github.com:iCode-Academy/vip-fullstack-starter.git` хаягийг харуулна.
   - `ls` нь репозиторийн файлуудыг жагсаана.
4. `git clone` нь `fatal: destination path 'vip-fullstack-starter' already exists` гэвэл хавтас Desktop дээр аль хэдийн байна. Clone мөрийг алгасаад `cd vip-fullstack-starter` гэж бич.
5. VS Code дээр **File → Open Folder** → `Desktop/student_exercises/vip_fullstack/vip-fullstack-starter`-ийг сонго.
6. Одоо Даваа гарагийн хичээлд бэлэн. `vip-fullstack-starter` дотор салбараа үүсгэ:

   ```bash
   git switch -c week-01-day-01
   ```

## Алдаа гарвал

| Харагдах зүйл | Юу хийх вэ |
|---|---|
| `command not found: gh` | `gh` хэрэггүй. Дээрх `ssh-keygen`, `ssh -T git@github.com`, `git clone`-ыг ашигла. |
| `ssh-keygen: command not found` | `xcode-select --install` ажиллуулж Apple Command Line Tools суулгаад, Terminal-аа шинээр нээ. |
| `Permission denied (publickey)` | `cat ~/.ssh/id_ed25519.pub`-ийг дахин хуулж, GitHub → Settings → SSH and GPG keys хэсэгт бүтэн мөр нь хадгалагдсан эсэхийг шалга. |
| `Host key verification failed` | `ssh -T git@github.com`-ийг дахин ажиллуулж, хурууны хээний асуултад `yes` гэж бич. |
| `Repository not found` | Багшийн урилгыг зөвшөөрч, сангийн нэрний бичлэгийг шалгаад, хаягийг **Code → SSH** товчоос дахин хуул. |
| Push хийх бүрд `Enter passphrase` асуудаг | Түлхүүр үүсгэхдээ нууц үг сонгосон байна. Асуухад бич (дэлгэц дээр харагдахгүй). |
| `fatal: destination path already exists` | Хавтас Desktop дээр аль хэдийн байна. Дахин clone хийхгүйгээр `cd vip-fullstack-starter` гэж бич. |
| `cat` хийсний дараа хуулах зүйл харагдахгүй | `cat ~/.ssh/id_ed25519.pub`-ийг дахин ажиллуулаад `ssh-ed25519`-ээр эхэлсэн нэг мөрийг бүтнээр нь сонго. |

## AI туслахаас алхам бүрээр тусламж авах

Энэ зааврыг AI туслахдаа өгөөд дараах хүсэлтийг хуулж оруулаарай.

> Би GitHub болон Terminal-ийг анх удаа ашиглаж байна. Энэ зааврын дагуу надад монголоор нэг удаад нэг алхам тайлбарла. Би өөрийн Mac дээр `ssh-keygen`-ээр SSH түлхүүр үүсгэж, нийтийн түлхүүрээ GitHub-д нэмж, `ssh -T git@github.com`-ээр шалгаад, репозиторио `~/Desktop/student_exercises/vip_fullstack` руу `git clone` хийх хэрэгтэй. `gh` эсвэл GitHub CLI бүү санал болго; зөвхөн `ssh-keygen`, `ssh`, `git` ашиглана. Эхлээд GitHub бүртгэлтэй эсэх, форк хийх эсвэл өөрийн хувийн репозиторийг ашиглах эсэхээс асуу. Дараа нь нэг удаад нэг команд өгч юу хийдгийг тайлбарлаад, алхам бүрийн дараа дэлгэц дээр юу харагдаж байгааг асуугаад хариуг минь хүлээ. Алдаа гарвал юу учраасныг тайлбарлаад нэг заслыг л хэл. Нууц үг, баталгаажуулах код, хувийн түлхүүр бүү асуу.

[GitHub-ийн бүртгэл үүсгэх заавар](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github) · [Форк хийх заавар](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo) · [SSH түлхүүр үүсгэх](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) · [SSH түлхүүр нэмэх](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) · [SSH шалгах](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) · [Репозитори clone хийх](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
