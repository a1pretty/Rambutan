# Rambutan
MP3 player and music collection manager for Windows 3.1. Browse by artist and album, search, build tabbed playlists, queue songs, edit tags and change skins, with a Strawberry-style layout. Plays VBR files and runs on a 386 or better. 16-bit C and assembly.


Rambutan 1.1 - MP3 player and music collection for Windows 3.1
==============================================================

Rambutan finds the MP3 files on your disk, sorts them by artist and
album, and lets you build playlists from them. The way it works is
inspired by the Strawberry music player for Linux. Decoding, sound,
tags and skins come from Flame MP3 Player 1.32.

NEEDS
  Windows 3.1 or 3.11, a 386 or better, a sound card with a Windows
  wave driver, about 1 MB of disk space.

INSTALLING
  Put RAMBUTAN.EXE, RAMSKIN.EXE and the SKINS directory together in one
  directory, for example C:\RAMBUTAN. In Program Manager choose
  File > New > Program Item and type C:\RAMBUTAN\RAMBUTAN.EXE.
  The directory must not be read-only: Rambutan keeps its files there.

FIRST START
  Click "Click to choose a music folder" in the left panel (or
  use Options > Options), open the folder and click OK. Rambutan looks
  through it and everything below it. You can go on using it meanwhile.
  Several folders: put ; between them, for example C:\MUSIC;D:\MP3

THE LEFT PANEL
  Collection   artists, albums and songs; + opens, - closes. Type in
               Search to find words in titles, artists and albums.
  Playlists    open playlists and the .M3U files in your playlist folder
  Queue        songs to play next, before the playlist goes on
  Files        disks and directories
  Playing      everything about the song being played

  Double-click a song, album or artist to add it to the playlist, or drag
  it where you want it: into the playlist, onto a tab, onto + (a new
  playlist) or onto the Queue button. The right mouse button has more.

  Ctrl+click and Shift+click select several files, folders, songs or
  albums, in every view. Then drag them all, or press Enter to add them.
  A folder brings the songs of the folders inside it too.

PLAYLISTS
  Up to 10 are open at once, each on its own tab; they are still there
  the next time. Double-click a tab to rename it. Click a column title
  to sort (again: Z to A). Drag songs to move them. Ctrl+click and
  Shift+click select several. "Q1" in the # column = first in the queue.

KEYS (all of them: F1)
  Space play/pause     Enter play or add     Del remove
  Left/Right 5 seconds back/forward     Ctrl+Left/Right previous/next
  Ctrl+Up/Down volume  Ctrl+D queue      Ctrl+F search   Ctrl+T edit tags
  Ctrl+1 to 5 left panel     F5 look for new songs     Tab other panel

SPLASH SCREEN
  Options > Options > "Show the splash screen at startup" turns it on or
  off and sets how long it stays (1 to 10 seconds). A click or a key
  closes it at once. There are two pictures: one for 16 colours and one
  for 256 or more. Rambutan picks the right one.

SKINS
  Options > Skin. "Windows colours" follows Control Panel. Manage skins
  makes, copies, renames, deletes and edits them (with RAMSKIN.EXE).
  Skins from Flame MP3 Player work too: copy the .SKN files into SKINS.

IF THE SOUND STUTTERS (slow PC), in the Options menu:
  switch off Spectrum analyser; choose Mono and/or Half sample rate;
  choose Buffering > Long.

FILES RAMBUTAN MAKES
  RAMBUTAN.LIB  the collection (delete it to start again)
  RAMBUTAN.TAB  the open playlists
  RAMBUTAN.INI  settings, in the Windows directory
  Your music files are never changed, except when you edit tags.

LIMITS
  8,000 songs; 4,000 in one playlist; 200 in the queue. Cover pictures
  are not shown yet. Only one Rambutan can run at a time.

Free software under the GNU General Public License, version 2 or later
(see COPYING). MP3 decoder: libmad 0.15.1b, (C) 2000-2004 Underbit
Technologies, Inc.

CHANGES
  1.1  Ctrl+click and Shift+click in the left panel. Dragging a folder
       takes the songs in its subfolders. New mouse pointers for dragging.
       A message when a folder has no songs.
  1.0  First version.
