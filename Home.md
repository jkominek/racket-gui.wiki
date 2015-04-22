Note:

For implementing fullscreen on windows, refer to how gtk does it:
https://github.com/GNOME/gtk/blob/bbac0eb3b938769d450310022ab7d5e8109525e4/gdk/win32/gdkwindow-win32.c#L2813

summary:
* on fullscreen
1 get dimensions of current monitor
2 store current window size
3 make window size match current monitor size, adjust style, move to (0,0)
* on unfullscreen
1 retrieve stored window size
2 set window to previous size and position, adjust style

detecting fullscreen:
http://stackoverflow.com/questions/7009080/detecting-full-screen-mode-in-windows?s=1|5.6647
(maybe not great, but a starting point)