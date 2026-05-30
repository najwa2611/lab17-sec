
# 🧪 LAB 17 : Cracker OWASP Uncrackable Android Level 3 
---

## 🎯 Objectifs d’apprentissage

À la fin de ce laboratoire, tu seras capable de :

- Décompiler et patcher une APK (smali + Java)
- Analyser une librairie native (`.so`) avec **Ghidra**
- Contourner l’anti‑debug, anti‑Frida, anti‑root et les vérifications d’intégrité
- Déboguer en live avec `gdb` et modifier des registres
- Comprendre un XOR byte par byte et calculer le mot de passe secret
- Utiliser uniquement des outils **gratuits** (Android Studio, Ghidra, apktool, jadx)

---

## 📦 Prérequis

| Outil | Lien / Commande |
|-------|----------------|
| Android Studio | [developer.android.com/studio](https://developer.android.com/studio) – créer un émulateur ARM64 (API 30+) |
| Ghidra | [ghidra-sre.org](https://ghidra-sre.org) |
| Jadx-GUI | [github.com/skylot/jadx](https://github.com/skylot/jadx/releases) |
| apktool | `sudo apt install apktool` ou [apktool.org](https://apktool.org/docs/install) |
| Python 3 | – |
| APK cible | `wget https://github.com/OWASP/owasp-mstg/raw/master/Crackmes/Android/Level_03/UnCrackable-Level3.apk` |

Installe et lance l’APK sur l’émulateur :
```bash
adb install UnCrackable-Level3.apk
```

---

## 🔍 Étape 1 : Analyse statique avec Jadx-GUI

1. Ouvre `UnCrackable-Level3.apk` dans **Jadx-GUI**
2. Parcours : `sg.vantagepoint.uncrackable3` → `MainActivity`
3. Repère les méthodes :
   - `verifyLibs()` : vérifie CRC des `.so` et du DEX via une fonction native `baz()`
   - `onCreate()` : appelle `showDialog()` si root ou `tampered != 0`
4. `System.loadLibrary("foo")` → la logique de vérification est native

---

## 🛠️ Étape 2 : Décompiler avec apktool

```bash
apktool d UnCrackable-Level3.apk -o uncrackable3
```

Obtiens :
- `smali/` – code intermédiaire modifiable
- `lib/arm64-v8a/libfoo.so` – bibliothèque native

---

## 🧩 Étape 3 : Patch smali (supprimer root / tampering)

### Fichier à modifier
```
uncrackable3/smali/sg/vantagepoint/uncrackable3/MainActivity.smali
```

### Recherche (`Ctrl+F`) : `showDialog`

Tu trouves ce bloc dans `onCreate` :
```smali
:cond_0
const-string v0, "Rooting or tampering detected."
invoke-direct {p0, v0}, Lsg/vantagepoint/uncrackable3/MainActivity;->showDialog(Ljava/lang/String;)V
```

### Patch recommandé
Remplace ces **deux lignes** par :
```smali
return-void
```

### Sauvegarde, recompile, signe, installe
```bash
apktool b uncrackable3 -o UnCrackable-Level3-patched.apk
apksigner sign --ks ~/.android/debug.keystore UnCrackable-Level3-patched.apk
adb install -r UnCrackable-Level3-patched.apk
```

✅ L’application s’ouvre sans message d’erreur.

---

## 🔧 Étape 4 : Patch de la librairie native (anti‑debug / anti‑Frida)

1. Copie `libfoo.so` depuis `uncrackable3/lib/arm64-v8a/`
2. Ouvre **Ghidra** → New Project → Import File
3. Cherche la fonction `sub_73D0` (dans `.init_array`, exécutée au chargement)
4. Cette fonction :
   - lit `/proc/self/maps` pour chercher `"frida"` ou `"exposed"`
   - utilise `ptrace` pour l’anti‑debug
5. **Patch** : première instruction → remplacer par `RET`  
   (Ghidra : `Edit → Patch Instruction → RET`)
6. Exporte la librairie modifiée (`File → Export`) et remplace l’ancienne dans `uncrackable3/lib/arm64-v8a/`
7. Recompile, signe, installe (voir commandes ci‑dessus)

---

## 🔐 Étape 5 : Analyser la logique native (vérification du mot de passe)

### 1. Retourner au point d’entrée Java
Dans `MainActivity` → méthode `verify(View view)` :
```java
if (this.check.check_code(string)) { ... }
```
`check_code` est native.

### 2. Trouver la fonction native dans Ghidra
Cherche `Java_sg_vantagepoint_uncrackable3_Check_check_code`  
Elle appelle `FUN_001012c0` – c’est la logique principale.

### 3. Observer l’obfuscation
- Boucle LCG (`0x41c64e6d + 0x3039`)
- `malloc(0x10)` répétés
- Liste chaînée opaque

👉 Tout cela est du **bruit** pour compliquer l’analyse statique.

### 4. Se concentrer sur la **fin** de `FUN_001012c0`
Juste avant le retour, on trouve trois constantes (24 octets au total) en **little‑endian** :

```
1d 08 11 13 0f 17 49 15  0d 00 03 19 5a 1d 13 15
08 0e 5a 00 17 08 13 14
```

### 5. Suivre l’utilisation du buffer
Ce buffer est XORé avec une clé fixe (`pizzapizzapizzapizzapizzapizza`) puis comparé à l’entrée utilisateur.

### 6. Script Python de décode
```python
# decode_key.py
encoded = bytes.fromhex("1d0811130f1749150d0003195a1d1315080e5a0017081314")
xor_key = b"pizzapizzapizzapizzapizzapizza"   # 24 octets

secret = bytes(a ^ b for a, b in zip(encoded, xor_key))
print("🔑 Clé secrète trouvée :", secret.decode())
```

**Résultat** :
```
🔑 Clé secrète trouvée : making owasp great again
```
