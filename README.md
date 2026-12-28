# -rerere-bilan-takroriy-konfliktni-avtomatlashtiring
Quyida `git rerere` (`reuse recorded resolution`) yordamida bir xil konfliktni yozib olish va keyingi safar avtomatik yechish bo‘yicha to‘liq terminal ssenariysi keltirilgan.

### 1. Repozitoriy, `main` va `feature-x` branchlarini yaratish va konflikt hosil qilish

```bash
mkdir git-rerere-demo && cd git-rerere-demo
git init -b main

# Boshlang'ich fayl va commit (main)
printf "greeting = hello\n" > config.txt
git add config.txt
git commit -m "chore: initial config"

# feature-x branchini yaratib, o'sha qatorni o'zgartiramiz
git checkout -b feature-x
printf "greeting = hi from feature-x\n" > config.txt
git commit -am "feat: update greeting in feature-x"

# main branchga qaytib, XUDDI SHU qatorni boshqacha o'zgartiramiz
git checkout main
printf "greeting = welcome from main\n" > config.txt
git commit -am "feat: update greeting in main"

```

---

### 2. `rerere` ni yoqish, konfliktni qo‘lda yechish va commit qilish

`rerere.enabled` yoqilganda Git konflikt yuz berganda uning ko‘rinishini keshlaydi; konfliktni yechib `git add` / `git commit` qilganingizda esa yechimni saqlaydi.

```bash
git config rerere.enabled true

# feature-x ni main ga merge qilib, konflikt chaqiramiz
git checkout feature-x
git merge main

```

Kutiladigan chiqish (konflikt va yechimning yozib olinishi):

```text
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Recorded preimage for 'config.txt'
Automatic merge failed; fix conflicts and then commit the result.

```

Endi `config.txt` ni qo‘lda yakuniy holatga keltiramiz, `git add` qilamiz va `git commit` orqali saqlaymiz (aynan `git add` / `git commit` bosqichida `Recorded resolution` chiqadi):

```bash
printf "greeting = welcome from main and feature-x\n" > config.txt
git add config.txt
git commit -m "merge: resolve greeting conflict"

```

Kutiladigan chiqish:

```text
Recorded resolution for 'config.txt'.
[feature-x a1b2c3d] merge: resolve greeting conflict

```

---

### 3. `.git/rr-cache/` ichidagi kesh fayllarni ko‘rish

`rerere` saqlagan kesh katalogi va ichidagi fayllarni `ls` bilan tekshiramiz:

```bash
ls -la .git/rr-cache/
ls -la .git/rr-cache/*/*

```

Kutiladigan ko‘rinish (`<hash>` o‘rnida haqiqiy konflikt id'si bo‘ladi):

```text
.git/rr-cache/:
total 0
drwxr-xr-x ... .
drwxr-xr-x ... ..
drwxr-xr-x ... <conflict-id>/

.git/rr-cache/<conflict-id>/:
-rw-r--r-- ... postimage
-rw-r--r-- ... preimage

```

* `preimage` — konflikt yuz bergan holat (konflikt markerlari bilan).
* `postimage` — siz qo‘lda yechgan va commit qilgan yakuniy natija.

---

### 4. `feature-x` ni RESET qilish va merge'ni qayta ishga tushirish

Endi `feature-x` ni konfliktli merge'dan oldingi commitga (`HEAD~1`) qaytaramiz va `git merge main` ni yana bajaramiz:

```bash
git reset --hard HEAD~1
git merge main

```

Kutiladigan chiqish (`rerere` konfliktni avtomatik qo‘llaydi, lekin yakuniy `git add` va `git commit` ni o‘zingiz tasdiqlaysiz):

```text
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Resolved 'config.txt' using previous resolution.
Automatic merge failed; fix conflicts and then commit the result.

```

Avtomatik yechilgan faylni tekshirib, yakunlaymiz:

```bash
cat config.txt
# greeting = welcome from main and feature-x

git add config.txt
git commit -m "merge: re-apply resolved greeting conflict"

```

> **Eslatma (`rebase` holati uchun):** Agar `merge` o‘rniga `git rebase main` ishlatsangiz, `rerere` konfliktni avtomatik `postimage` ga ko‘chiradi; siz faqat `git add config.txt && git rebase --continue` bilan davom ettirasiz (`git config rerere.autoupdate true` qilsangiz, `git add` ham avtomatik bajariladi).
