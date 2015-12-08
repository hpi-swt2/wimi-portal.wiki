# (under construction) Anleitung zur Lokalisation

Zur Realisierung der Lokalisation wird das [I18n](http://guides.rubyonrails.org/i18n.html) gem verwendet.

Das Wimi-Portal soll von Nutzern in englischer und deutscher Sprache genutzt werden können.
Daher müssen alle textuellen Inhalte in beiden Sprachen vorhanden sein. 
Die verwendete Sprache wird vom Nutzer über sein Profil eingestellt, wobei Englisch der Default ist.

Damit die Beiträge zu diesem Projekt dieser Anforderung entsprechen, wird in den folgenden Abschnitten eine Übersicht über folgende Aspekte gegeben:
* Organisation der Localisationsdateien
* Lazy Lookup 
* Fehlerbehandlung
* Lokalisation von HTML-Text
* Lokalisation von Buttons
* Lokalisation im Kontext eines Models und seiner Attribute

## Organisation der Lokalisationsdateien
Dieser Abschnitt deckt die ORganisation der Dateien, sowie ihre interne Struktur ab.

### Externe Organisation
Im Verzeichnis **_config/locales_** des Wimi-Portals liegen die Lokalisationsdateien des Projektes im YAML-Format.
Prinzipiell ist eine Aufteilung der Lokalisationen auf beliebige Dateien in diesem Verzeichnis möglich, denn in **_config/initializers/locale.rb_** ist folgender Eintrag enthalten: **```I18n.load_path += Dir[Rails.root.join('lib', 'locale', '*.{rb,yml}')]```**.
Darüber werden alle YAML und RUBY Dateien im locale-Verzeichnis erfasst.

Zur Zeit sind folgende Dateien enthalten:
* de.yml 
* de.bootstrap.yml
* devise.de.yml
* validates_timeliness.de.yml
* en.yml
* en.bootstrap.yml
* devise.en.yml
* validates_timeliness.en.yml

Die Dateien en.yml und de.yml beinhalten die Einträge die sich im Kontext von Modelle und deren Attributen befinden. 
Die Bootstrap Dateien dienen den HTML-Elementen bzw. statischen Texten. Die verbleibenden Dateien (devise und timeliness) werden von den entsprechenden Gems genutzt.

### Interne Organisation:

Auf der ersten Ebene der Hierarchie jeder Lokalisationsdatei liegt der Sprachenindex (en bzw. de).
Jede weitere Ebene ist in einer Folgezeile und **2 Leerzeichen eingerückt**.

Zum Beispiel:
```
de:
  home:
    index:
      welcome: "wilkommen"
  helpers:
    application_tabs:
      home: "Startseite"
      profile: "Profil"
      sign_in: "Anmelden"
      login: "Anmelden"
      logout: "Abmelden"
    actions: "Aktionen"
```

Will man eine Übersetzung addressieren, so kann man ihn aufgrund der Hierarchie eindeutig addressieren.
Der folgende Abschnitt zeigt, mit welcher Funktionalität der unter Umständen lange Pfad abgekürzt werden kann.

## Lazy Lookup

Eine Funktion mit der in Rails die Lokalisation erleichtert wird, ist der so genannte Lazy Lookup. Durch diese Funktion des Gems ist Rails in der Lage, die passende Übersetzungin den Lokalisationsdateien selbstständig zu finden.
So kann man z.B. schreiben:
**```<%= t('.welcome') %>```**
Anstelle des voll ausgeschriebenen Pfades:  
**```<%= t('home.index.welcome') %>```**

Die Lesbarkeite des Codes wird dadurch Unterstützt.

## Fehlerbehandlung

**Was passiert wenn man einen solches Statement in die HTML Datei einträgt, es jedoch vergisst, die Übersetzung in den YAML-Dateien hinzuzufügen?**

Unter _config/environments_ liegen die Dateien _development.rb_ und _test.rb_. Beide Dateien enthalten folgenden Eintrag:
 **```config.action_view.raise_on_missing_translations = true```**
Dieser Eintrag bewirkt, dass bei fehlender Übersetzung eine Exception geworfen wird. Die Exception wird anstelle der geforderten View angezeigt und enthält neben dem eindeutigen Hinweis, dass eine Übersetzung fehlt, den entsprechenden Pfad in der Lokalissationsdatei, an deren Stelle Rails den korrekten Eintrag erwartet.

Eine weitere Folge dieser Zeile ist, dass Test fehlschlagen. Jedoch ebenfalls mit eindeutigen Hinweisen darauf, dass eine Übersetzung fehlgeschlagen ist und welche Stelle davon betroffen ist.

Somit soll sichergestellt werden, dass die in den Views angegebenen Übersetzungen auch nicht vergessen werden in die YAML-Dateien einzupflegen

## Lokalisation von HTML-Text

Wie bereits im Abschnitt zum Lazy Lookup angegeben, soll ein Statement zur Lokalisation in einer View wie folgt aussehen **```<%= t('.welcome') %>```** und der passende Eintrag in den YAML-Dateien existieren (sonst gibt es eine Exception).












## Lokalisation von Buttons



```<%= f.submit nil, class: 'btn btn-primary' %> ```

```
de:
  home:
    index:
      welcome: "wilkommen"
  helpers:
    application_tabs:
      home: "Startseite"
      profile: "Profil"
      sign_in: "Anmelden"
      login: "Anmelden"
      logout: "Abmelden"
    actions: "Aktionen"
    links:
      back: "Zurück"
      cancel: "Abbrechen"
      confirm: "Sicher?"
      destroy: "Löschen"
      new: "Neu"
      edit: "Bearbeiten"
      edit_leave: "Resturlaub bearbeiten"
    titles:
      edit: "%{model} bearbeiten"
      save: "%{model} speichern"
      new: "%{model} erstellen"
      delete: "%{model} löschen"
    language:
      lang: "Sprache"
      english: "Englisch"
      german: "Deutsch"
    submit:
      create: "Erstelle %{model}"
      update: "Aktualisiere %{model}"
```





```<%= link_to t('.cancel', :default => t("helpers.links.cancel")), current_user, class: "btn btn-default" %>```

## Lokalisation im Kontext eines Models und seiner Attribute

Nehmen wir z.B. die Index-View der Projekte. Dort findet sich in der aller ersten Zeile folgender Eintrag:
**```<%- model_class = Project -%>```**
Ähnliches findet sich in den **_*._form.html.erb_** wieder:  
**```<%= form_for @project, :html => { :class => "form-horizontal project" } do |f| %>```**

Über diese Einträge ist es nun möglich direkt auf Attributsname der entsprechenden Modellklasse zuzugreifen und übersetzen zu lassen:
**```
<div class="control-group">
    <%= f.label :title, :class => 'control-label' %>
    <div class="controls">
      <%= f.text_field :title, :class => 'form-control' %>
    </div>
    <%= error_span(@project[:title]) %>
  </div>
```**








Manchmal ist es jedoch notwendig den vollen Pfad anzugeben, so z.B: bei der Lokalisation der Navigationsleiste:
**```<%= menu_item t("activerecord.models.project.other"), projects_path %>```**

In diesem Fall wird sich auf den Namen eines Modells bezogen
```de:
  activerecord:
    models:
      expense:
        one: "Kostenabrechnung"
        other: "Kostenabrechnungen"
      holiday:
        one: "Urlaubsantrag"
        other: "Urlaubsanträge"
      project:
        one: "Projekt"
        other: "Projekte"```













```
     <%- model_class = Project -%>
       <div class="page-header">
       <h1><%=t '.title', :default => model_class.model_name.human(:count => 2).titleize %></h1>
     </div>
```





```
      <div class="form-group">  
        <%= f.label :last_name, class: 'control-label' %>  
        <%= f.text_field :last_name, value: @user.last_name, class: 'form-control' %>  
        <%= error_span(@user[:last_name]) %>  
      </div>  
```
