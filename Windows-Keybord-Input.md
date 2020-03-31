## Scanncode / Virtual-key code
Tastatur erzeugt beim drücken/loslassen einer Taste, jeweils einen eindeutigen, geräteabhängigen Scanncode.
Der Tastaturtreiber wandelt den Scanncode in einen geräteunabhängigen, vom System festgelegten Wert, den sogenannten virtual-key Code um. Die Nachricht wird zuerst in die System Message Queue gelegt. Danach wird diese entfernt und in die Message Queue vom jeweiligen Thread gelegt. Danach kann die Nachricht mit DispatchMessage an die WindowProc weitergegeben werden.

## Keyboard focus
"Aktive" Fenster erhalten den keyboard focus was bewirkt das der Thread von besagtem aktiven Fenster alle Eingabe der Tastatur in Form von Nachrichten erhält. (z.B WM_KEYDOWN, WM_KEYUP).
Wenn man das Fenster wechselt (Alt + Shift, anderes anklicken ect.) wird der keyboard focus auf das neue Fenster übertragen.
Das alte Fenstern empfängt keine Nachrichten mehr (außer es handelt sich um ein child Window)