Data folder is configured in `/app/config/parameters.yml`(`.dist`).

The data folder has the structure **`<type>/<name>`**.
Currently there are two types: `core` and `plugin`. Some examples are:
* plugin/data
* plugin/do
* core/dokuwiki

Each folder represents a single extension.
The following folders are possible:
* _repository_: local git checkout of the extension
* _tmp_: temporary folder. it is used to process language updates.
* _lang_: contains a single file per available language of the extension.
* _updates_: a file `<id>.update` with the user translations as serialized php arrays. Id in file names correspondent to the entries in the translationUpdate table.