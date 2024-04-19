## Per disabilitare wayland e far andare Anydesk:
* Digitare nel terminale il comando: `sudo gedit /etc/gdm3/custom.conf`
* Rimuovere il commento alla riga n.7, 10 e 11
>   7 | WaylandEnable = false

>  #Enabling automatic login

>  10 | AutomaticLoginEnable = true

>  11 | AutomaticLogin = [mettere qui l'utente in uso]