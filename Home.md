Wenn das WM_CLOSE Event eine 0 zurück gibt, wird das Fenster nicht geschlossen.
WM_DESTROY wird aufgerufen nachdem das Fenster nicht mehr sichtbar ist und bevor es endgültig zerstört wird.
DefWindowProc zerstört das Fenster standardmäßig.

![Window Close Flow chart](https://docs.microsoft.com/en-us/windows/win32/learnwin32/images/wmclose01.png)