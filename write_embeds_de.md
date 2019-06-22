<img align="right" src="https://raw.githubusercontent.com/joblo2213/Minzomat/master/images/minzomat.png" height="128" width="128">  

# Erstellen von Embeds 
Um sogenannte Embeds zu erstellen must du nur eine Nachricht in einen Textkanal schicken, in dem du die nötige Berechtigung zum Verwalten von Nachrichten hast.

Um dem Bot deutlich zu machen, dass deine Nachricht als embed dargestellt werden soll beginne die erste Zeile deiner Nachricht mit `$embed:`.  
In den folgenden Zeilen gibst du die Instruktionen / den Inhalt für das Embed an.

### Schlüsselwörter

Um Einstellungen wie den embed Autor oder die Farbe zu ändern musst du den folgenden Schlüsselwörtern Werte zuweißen:

* `$autor:`/`$a:` - der Name des Autors der im Embed angezeigt werden soll

* `$authorUrl:`/`$author-url:`/`$au:` - der Link der aufgerufen werden soll wenn man auf den Namen klickt   
_(wird ignoriert wenn du keinen Autor-Namen angibst)_

* `$authorIcon:`/ `$author-icon:`/`$ai:` - Link zum Profilbild des Autors  
_(wird ignoriert wenn du keinen Autor-Namen angibst)_

* `$titleURL:`/`$title-url:`/`$url` - Der Link der Link der aufgerufen werden soll wenn man auf den obersten Titel im Embed klickt
_(wird ignoriert wenn es keinen Titel gibt)_

* `$thumbnail:`/`$thumbnailImage:`/`$thumbnail-image:`/`$ti:` - Das Bild das in der oberen, rechten ecke des Embeds angezeigt wird, auch _Thumbnail_ genannt.

* `$image:`/`$i:` - Das große Bild das mitten im Embed angezeigt wird

* `$video:`/`$video:` - Das Video das mitten im Embed angezeigt wird 

* `$timestamp:`/`$t:` - Die Zeit die in der Fußzeile des Embeds angezeigt wird im [ISO_8601](https://wikipedia.org/wiki/ISO_8601) Format (_z.B.: `2019-06-15T12:26:01+02:00`_. `now` lifert die aktuelle Zeit

* `$footer:`/`$f:` - Text der in der Fußzeile angezeigt wird

* `$footerImage:`/`$footer-image:`/`$fi:` - Kleines Bild das neben dem Fußzeilentext angezeigt wird 
_(will be ignored if no footer text is specified)_

* `$color:` / `$c:` - Farbe des Streifens auf der rechten Seite des Embeds. Erlaubte Formate sind Hexadezimal (`#1884B2`), RGB (`rgb(24,132,178)`), HSB (`hsb(197.92,0.8652,0,7)`) oder der englische name einer Farbe.

All diese Instruktionen können weggelassen werden wenn sie nicht benötigt werden.
Sie müssen am Anfang einer Zeile stehen, gefolgt von dem zugewießenen Wert mit einem Leerzeichen dazwischen.  
Wenn du willst kannst du um die Werte herum Anführungszeichen (`"wert"`/`'wert'`) setzen, du musst aber nicht.

### Text

Der Text kann in mehrere Abschnitte unterteilt werden, discord nennt sie ''fields.  
Jeder Abschnitt beginnt mit einer Überschrifft, diese kann aber leer gelassen werden.  
Du kannst entweder bis zu drei Abschnitte [in Spalten nebeneinander](images/embed_in_line.png) (`in line` genannt), oder [alle übereinander](images/embed.png) packen.

Den Text in Abschnitte zu unterteilen ist ganz einfach, beginne einfach die Zeile mit der Überschrifft mit einem `#`.  
Sollen die Überschriften in Spalten angezeigt werden, mach einfach zwei (`##`).
Im Beispiel wird das klarer.

Du kannst ganz normal disocrds [Formatierung](https://support.discordapp.com/hc/de/articles/210298617-Markdown-Text-101-Chat-Formatierung-Fett-Kursiv-Unterstrichen-) verwenden, außerdem auch Erwähnungen und Emojis (leider werden Benutzerdefinierte Emojis hier nicht unterstützt 😕). Außerdem kannst du Links einbinden, so wird z.B. aus `[klick mich](http://whatthefuckshouldimakefordinner.com)` [klick mich](http://whatthefuckshouldimakefordinner.com).  

