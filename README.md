# Parallax Scroll Effect

Eine Landingpage mit Parallax-Scroll-Effekt (HTML, CSS, Vanilla JavaScript): Beim Scrollen bewegen sich mehrere Bildebenen (Sterne, Mond, Berge) unterschiedlich schnell und erzeugen so einen Eindruck von Tiefe.

## Demo

![Parallax Scroll Effect](ParallaxScrollAnimation.gif)

## Funktionen

- **Mehrschichtiger Parallax-Effekt** beim Scrollen: Sterne, Mond, Berge im Hintergrund und Vordergrund bewegen sich jeweils mit eigener Geschwindigkeit
- **Zusätzliche Bewegungseffekte** für Überschrift, Button und Navigation beim Scrollen
- **Responsive Navigation** mit Hover-Effekten
- **Zweiter Inhaltsbereich**, der unterhalb des Parallax-Abschnitts erreichbar ist

## Technologien

- HTML5
- CSS3 (u. a. `mix-blend-mode`, Gradients, `object-fit`)
- Vanilla JavaScript (Scroll-Event-Handling, ohne Frameworks/Bibliotheken)

## Funktionsweise

Bei jedem `scroll`-Event wird die aktuelle Scroll-Position (`window.scrollY`) ausgelesen. Jede Bildebene bekommt einen eigenen Geschwindigkeitsfaktor (z. B. `value * 0.25` für die Sterne, `value * 1.05` für den Mond), wodurch sich Ebenen im Hintergrund langsamer bewegen als Ebenen im Vordergrund. Diese unterschiedlichen Geschwindigkeiten erzeugen die Illusion von Tiefe.

## Bildquellen & Attribution

Die verwendeten Illustrationen (Sterne, Mond, Berge) wurden nicht selbst erstellt, sondern stammen von [Magnific](https://www.magnific.com) (Künstler: [upklyak](https://www.magnific.com/author/upklyak)), verwendet im Rahmen der kostenlosen Lizenz.

**Designed by [Magnific](https://www.magnific.com)**

Das Grundkonzept für diesen Parallax-Effekt orientiert sich an folgendem Tutorial: [YouTube-Video](https://www.youtube.com/watch?v=1wfeqDyMUx4)

## Ausführen

`index.html` (bzw. den entsprechenden Dateinamen) direkt im Browser öffnen (keine weiteren Abhängigkeiten oder Installation nötig).

## Was ich dabei gelernt habe

- Umsetzung eines mehrschichtigen Parallax-Effekts mit reinem JavaScript und dem `scroll`-Event
- Arbeiten mit CSS-Eigenschaften wie `mix-blend-mode` und `object-fit` für visuelle Effekte
- Korrekter Umgang mit lizenzierten Design-Assets, inklusive Attribution gemäß den Nutzungsbedingungen der Quelle
