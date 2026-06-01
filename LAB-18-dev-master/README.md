# LAB 18 : ViewModel et LiveData en Android


# Objectifs

Comprendre en profondeur pourquoi une variable classique est perdue à chaque rotation d’écran (changement de configuration).
Voir concrètement la limite de onSaveInstanceState() (ancienne méthode).
Maîtriser ViewModel (survit automatiquement à la destruction/re-création de l’Activity) + LiveData (lifecycle-aware : met à jour l’UI seulement quand l’Activity est active).
Découvrir les concepts internes : LifecycleOwner, Observer, ViewModelStore, MutableLiveData vs LiveData, setValue vs postValue.
Tester des scénarios réels : rotation multiple, changement de thème, kill processus (process death), thread background.
Appliquer les meilleures pratiques Android 2026 (Jetpack 2.10.0 stable).


postValue → thread background

#🏗️ Architecture

MVVM (Model - View - ViewModel)

Activity (View)
    ↓ observe
LiveData
    ↓
ViewModel (logique métier)

#⚙️ Configuration
Langage : Java
Minimum SDK : API 24
Jetpack Lifecycle : 2.10.0

#📦 Dépendances
def lifecycle_version = "2.10.0"

implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"

#🖥️ Interface
Affichage du compteur
Boutons :
➕ INCRÉMENTER
➖ DÉCRÉMENTER
🔄 RÉINITIALISER

#🔴 Partie 1 : Version classique (problème)
Variable locale dans Activity :
private int count = 0;

❌ Problèmes :
Perte des données lors de rotation
Gestion manuelle avec onSaveInstanceState
Code peu maintenable

#🟢 Partie 2 : Version moderne (solution)

✅ ViewModel
public class CounterViewModel extends ViewModel {
    private final MutableLiveData<Integer> count = new MutableLiveData<>(0);

    public LiveData<Integer> getCount() {
        return count;
    }

    public void increment() {
        count.setValue(count.getValue() + 1);
    }
}
✅ Observation LiveData
viewModel.getCount().observe(this, value -> {
    tvCount.setText(String.valueOf(value));
});

✅ Résultat
Données conservées après rotation ✔️
UI mise à jour automatiquement ✔️
Code propre (MVVM) ✔️
Aucun memory leak ✔️

#🧪 Tests réalisés
Test	Résultat
Rotation écran	✅ Données conservées
Changement thème	✅ OK
Process death	⚠️ nécessite SavedStateHandle
Thread background	✅ avec postValue
🔥 Bonus
Background thread
count.postValue(current + 1);
SavedStateHandle (persistance avancée)

Permet de conserver les données même après kill du processus.

#📊 Comparaison
Critère	Classique	ViewModel
Rotation	❌	✅
UI auto	❌	✅
Lifecycle-aware	❌	✅
Code propre	❌	✅

#  Conclusion

de maîtriser le cœur de l’architecture Android moderne !
Avant : rotation = perte de données + code sale.
Après : ViewModel + LiveData = données persistantes, UI toujours à jour, code propre, zéro memory leak, conforme aux règles Google 2026.
C’est exactement ce que utilisent toutes les apps professionnelles (Spotify, Netflix, Google apps…).
Ce lab est la base de MVVM + Jetpack. Vous pouvez maintenant l’appliquer à n’importe quelle app (liste, formulaire, compteur GPS, etc.).

# Aperçu

<img width="462" height="953" alt="lab18" src="https://github.com/user-attachments/assets/4b65bf13-b8f7-48cb-b5be-cacec0de3100" />

<img width="396" height="913" alt="lab18 2" src="https://github.com/user-attachments/assets/3ef859ce-1233-4b92-b5cf-027eb382e073" />

<img width="424" height="907" alt="lab18 3" src="https://github.com/user-attachments/assets/0348d977-040b-4ab8-91ed-40279cdcecd3" />



