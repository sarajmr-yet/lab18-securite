#  Lab 18 – FireStorm (Analyse et exploitation)

##  Informations générales
- Date d'analyse : 26/04/2026  
- Analyste : Sara Jamiri  
- APK analysé : FireStorm.apk  
- Package : com.pwnsec.firestorm  
- Outils utilisés : JADX, ADB, Frida, Python (Pyrebase)  

---

##  Objectif du challenge
L’objectif de ce laboratoire est d’analyser une application Android afin de récupérer un mot de passe caché. Cette application contient une fonction de génération du mot de passe qui n’est jamais appelée dans le flux normal. L’objectif est donc de comprendre cette logique, de forcer son exécution, puis de s’authentifier à Firebase pour récupérer le flag.

---

##  Étape 1 – Préparation de l’environnement
L’application a été installée sur un émulateur Android à l’aide de la commande :

adb install FireStorm.apk

La connexion ADB a été vérifiée avec succès. Frida a été installé sur le PC ainsi que sur l’émulateur via frida-server, permettant l’analyse dynamique.

---

##  Étape 2 – Analyse statique avec JADX
L’APK a été ouvert dans JADX. Le package principal identifié est :

com.pwnsec.firestorm

Dans la classe MainActivity, une méthode importante a été identifiée :

public String Password()

Cette fonction construit un mot de passe en combinant plusieurs chaînes récupérées depuis les ressources via getString(R.string.xxx). Elle appelle également une fonction native :

generateRandomString(...)

Il a été observé que cette fonction Password() n’est jamais appelée dans le flux normal de l’application, ce qui constitue un point clé du challenge.

---

##  Étape 3 – Analyse des ressources
Les ressources ont été analysées via resources.arsc. Les éléments suivants ont été extraits :

- Email Firebase : TK757567@pwnsec.xyz  
- Friday_Night : "It's Friday, and PwnSec CTF is here!!!!!"  
- Author : "TK757567"  
- JustRandomString : "or_is_it_random???"  
- URL : "https://pwnsec.xyz/flag?auth="  
- Token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...  

Le token contient également une valeur trompeuse :
FLAG{Fake_Flag}

---

##  Étape 4 – Analyse du mot de passe
La fonction Password() construit une chaîne à partir de plusieurs substring() :

- substring(5,9) sur Friday_Night → "Frid"  
- substring(1,6) sur URL → "ttps:"  
- substring(2,6) sur Author → "7575"  
- substring(5,8) sur "password" → "ord"  
- ajout de JustRandomString → "or_is_it_random???"  
- substring du Token  

Cela montre que le mot de passe est construit dynamiquement et ne peut pas être entièrement reconstitué statiquement.

---

##  Étape 5 – Exploitation avec Frida
Un script Frida a été utilisé pour intercepter la fonction Password() et récupérer sa valeur réelle :

Java.perform(function () {
    var MainActivity = Java.use("com.pwnsec.firestorm.MainActivity");
    MainActivity.Password.implementation = function () {
        var result = this.Password();
        console.log("PASSWORD = " + result);
        return result;
    };
});

La commande suivante a permis d’injecter le script :

frida -U -n com.pwnsec.firestorm -l hook.js

Cela a permis de récupérer dynamiquement le mot de passe correct.

---

##  Étape 6 – Authentification Firebase
Un script Python a été utilisé pour se connecter à Firebase :

email = "TK757567@pwnsec.xyz"  
password = "<PASSWORD_RECUPERE>"  

Après authentification, la base Firebase a été interrogée pour récupérer le flag.

---

##  Résultat final

PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!OR!5_It???}

---

##  Observations
- Le flag présent dans le token est un faux (Fake_Flag)  
- La fonction Password() est volontairement non utilisée  
- Le mot de passe réel est généré dynamiquement  
- L’analyse statique seule n’est pas suffisante  

---

## Recommandations
- Ne pas stocker de données sensibles dans les ressources  
- Protéger les fonctions critiques contre le hooking  
- Implémenter des protections anti-debug et anti-Frida  
- Déplacer la logique sensible côté serveur  

---

##  Captures (preuves)
-La récupération du mot de passe a été réalisée en analysant la fonction Password() et les ressources de l’application. La fonction étant non appelée, elle peut être exploitée dynamiquement pour obtenir le mot de passe final, permettant ensuite de récupérer le flag.
![JADX](demo1.png)  
![Strings](demo2.png)  
 

---

## Conclusion
Ce laboratoire met en évidence l’importance de sécuriser les applications Android. Même si une fonction n’est pas appelée, elle peut être exploitée via des outils comme Frida. L’analyse combinée statique et dynamique permet de contourner les protections et d’accéder aux données sensibles.
