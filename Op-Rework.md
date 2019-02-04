## Vocabulary

* **code_ref**: it is a reference in a git repository, such as `branch:master` or `tag:v3.2`.
Note that this reference may move over time (e.g. unless a project is dead, its master branch usually moves on), unlike a `commit_hash`.
* **revision**: it is a fixed point in git history (linked to a `commit_hash`).

## Foreseen code changes

### Registering a new operator class

* The user clicks on `+` at the bottom of the list of operator classes
* The user fills in a form:
  - code URL (URL of the repository)
  - code sub-dir (default "/"), greyed out until code URL has been validated
  - label `default revision:`, with a hourglass for now (will be replaced by a combobox when values are available)
* asynchronously, as soon as the user has filled in the code URL:
  - call `sakura.apis.hub.misc.list_code_revisions(code_url)`.
  - hub returns a list of triplets. 1st value is `branch:<name>` or `tag:<name>`, 2nd is the `commit_hash`, and 3rd is not used for now (it will be useful below). Example: `[("branch:master", "abcdefabcdef", ""), ("tag:v3.2" "eeeeeeffffffff", "")]`
  - the hourglass is replaced by a combobox filled with these values. We may actually just print the 1st value (`commit_hash` is not really useful because we propose only the last commit of a given branch at this time). The values of the combobox would just be `branch:master` and `tag:v3.2` in my example.
* The user validates the form. This causes:
  - a call to API: `sakura.apis.hub.op_classes.register(code_url, default_code_ref, default_commit_hash, code_subdir)`, with, for example, `default_code_ref="branch:master"` et `default_commit_hash = "abcdefabcdef"`.
  - When the call returns, we refresh the list of operator classes (or we just add the new list item).

### affichage de la liste des classes d'operateurs
* call `sakura.apis.hub.op_classes.list()` and print each operator class item, with:
  - some metadata (`op_cls.name`, `op_cls.short_desc`, `op_cls.code_url`, etc.)
  - `default revision`:
    * for the developer (to be precise, it is the `owner`, the user who has declared the operator class, as described above), he gets a combobox with:
      - the current value, pre-selected in the combo, given by `op_cls.default_code_ref` and `op_cls.default_commit_hash`. For example: `branch:master @abcdefabcdef (current)`
      - button `others...`. If user clicks on it:
        * call `sakura.apis.hub.misc.list_code_revisions(code_url, { reference_cls_id=<cls_id> })`. This is the same call as above, except that we indicate to the hub the operator class we are acting on, in order to let it return annotated entries.
        * the hub returns triplets again, but this time we will checkout the 3rd value which is an annotation. For example if `branch:master` moved on upstream, it will indicate it by returning `("branch:master", "cccccddddddd", "(HEAD, newer)")`. GUI will fill in the combobox by concatenating the 3 fields (for example `"branch:master @cccccddddddd (HEAD, newer)"`). Of course, hub will also return values of other branches or tags, values will be sorted, and include the current value (1st entry). As a result GUI can really overwrite the full content of the combobox.
        * if one of the other values (`others...`) is selected, then:
          - call `sakura.apis.hub.op_classes[<cls_id>].update_default_revision(code_ref, commit_hash)`, with for example `code_ref="branch:master"` and `commit_hash="cccccddddddd"`
          - when the call returns, update this entry of the list of operator classes by calling `sakura.apis.hub.op_classes[<cls_id>].info()`
    * Other users can only visualize the current value (they get a label instead of the combobox), for example `"branch:master @abcdefabcdef"`.

Note: the trick about button `others` allows to limit heavy processing: `list_code_revisions()` takes more than half a second to run, so we cannot afford to do it for all involved code repositories.

### modification dans l'instanciation d'un operateur:
-------------------------------------------------
Bien sûr, cette partie c'est le travail du backend, mais je le mets aussi pour y penser.
Quand on instancie un operateur, voici comment on détermine sa révision :
* si l'utilisateur a déjà instancié d'autres opérateurs de cette classe et qu'ils sont tous à la même révision, on reprend cette révision.
* sinon on prend la révision par défaut de cette classe d'opérateurs (op_cls.default_commit_hash, sélectionné via la combo du paragraphe ci-dessus).

### modification de la fenetre modale operateur:
--------------------------------------------
Dans l'onglet code peut-être, au dessus de l'editeur, on pourrait avoir un label "revision: " avec une combo pour mettre à jour et recharger le code. De manière similaire au cas de la classe d'opérateur, on aurait les valeurs suivantes:
  * la valeur en cours, préselectionnée dans la combo, donnée par op.code_ref et op.commit_hash, ex "branch:master @abcdefabcdef (current)"
  * bouton "others...". Si on clique:
    - appeler sakura.apis.hub.misc.list_code_revisions(code_url, { reference_op_id=<op_id> }). Meme principe que precedemment, mais en referencant cette instance de l'operateur et non sa classe.
    - il va nous retourner les triplets annotés, comme précédemment. En particulier, si la révision par défaut pour cette classe d'opérateurs est différente de la révision en cours (le devéloppeur a poussé un fix par exemple), le hub renverra cette option avec l'annotation "recommended".
    - si une de ces valeurs ("others...") est cliquée, alors:
      * demander à l'utilisateur s'il veut aussi que les autres instances de cette classe passent à la révision sélectionnée, ou juste celle-ci (petite fenetre modale intermediaire).
      * appeler sakura.apis.hub.operators[<op_id>].update_revision(code_ref, commit_hash, all_ops_of_cls=[true|false]), avec par exemple code_ref="branch:master" et commit_hash="cccccddddddd"
      * quand l'appel revient, rappeler le code d'affichage de la modale operateur, et de preference revenir sur l'onglet Code.

### code de rechargement d'un operateur:
------------------------------------
Quand l'utilisateur demande a changer de revision, il faut que le backend fasse cette operation, mais il faudra aussi qu'il recharge cette instance d'operateur (unload les modules python concernés, puis re-import), ce qui va me demander un peu de recherche sur internet