# LAB-15-Analyse-Dynamique-Android
Installer Frida (PC) et démarrer frida-server (Android)
1.1 Installer Frida côté PC
# Recommandé
python -m pip install --upgrade frida frida-tools

# Vérification
frida --version
python -c "import frida; print(frida.__version__)"
1.2 Préparer ADB et l’appareil
Sur l’appareil: Options développeur → activer « Débogage USB ».
Branchez en USB, acceptez l’empreinte de débogage.
adb devices
Attendu: l’appareil listé « device » (pas « unauthorized »).
1.3 Déployer et lancer frida-server
Identifier l’architecture CPU:
adb shell getprop ro.product.cpu.abi
Télécharger sur https://github.com/frida/frida/releases le frida-server-<version>-android-<arch>.xz correspondant à frida --version.
Décompresser (7‑Zip sous Windows), puis transférer et lancer:
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
Option (selon appareil):
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
Vérifier:
frida-ps -Uai
Remarque versions: la version client = version frida-server (sinon, erreur de connexion).
