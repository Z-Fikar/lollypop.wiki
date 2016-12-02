# Initial findings

https://travis-ci.org/Z-Fikar/lollypop/builds/179993570

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext. | Bears used |
| ---- | ----------- |
| .*   | FilenameBear, coalaBear, InvalidLinkBear |
| .yml | LineLengthBear, YAMLLintBear |
| .md  | MarkdownBear, LineLengthBear |
| .xml, .ui, .svg | XMLBear, LineLengthBear |
| .py  | PEP8Bear |
| .css | CSSLintBear |

Which file types are not supported?

Which file types had errors? 
.yml, .md, .xml, .ui, .svg, .py, .css

## Errors
```
Executing section Default...
data/org.gnome.Lollypop.gschema.xml
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/SelectionList.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/PlaylistView.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/RatingWidget.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ExternalSearchRow.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ExternalsPopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
src/web_jgm90.py
|  83| ••••••••••••f•=•Gio.File.new_for_uri("http://app.jgm90.com/cmapi/search/"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://app.jgm90.com/cmapi/search/ (HTTP Error: 404)
src/charts_itunes.py
| 273| ••••••••••••••••••••••••if•values[0]•==•'{http://itunes.apple.com/rss}id':
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://itunes.apple.com/rss}id (HTTP Error: 404)
data/LovedWidget.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/SearchPopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
src/search_spotify.py
| 158| ••••••••••••••••••••s•=•Gio.File.new_for_uri("https://api.spotify.com/"
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://developer.spotify.com/
data/AlbumDetailedWidget.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/DeviceManagerView.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
README.md
|   7| For•users:•http://gnumdk.github.io/lollypop-web
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to http://gnumdk.github.io/lollypop-web/
README.md
|  10| For•translators:•https://www.transifex.com/projects/p/lollypop/
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://www.transifex.com/gnumdk/lollypop/
README.md
|  47| $•git•clone•https://github.com/gnumdk/lollypop.git
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://github.com/gnumdk/lollypop
README.md
|  54| In•case•you•want•the•integration•with•[Last.fm](http://last.fm)•to•work•you•need•to•install•`pylast`
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to http://www.last.fm/
README.md
|  62| $•git•clone•https://github.com/gnumdk/lollypop.git
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://github.com/gnumdk/lollypop
data/FullScreen.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/icons/hicolor/lollypop.svg
|   2| <!--•Created•with•Inkscape•(http://www.inkscape.org/)•-->
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://inkscape.org/en/
data/icons/hicolor/lollypop.svg
|   6| •••xmlns:cc="http://creativecommons.org/ns#"
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://labs.creativecommons.org/demos/ns/
data/icons/hicolor/lollypop.svg
|  11| •••xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd (HTTP Error: 404)
data/icons/hicolor/lollypop.svg
|  12| •••xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://inkscape.org/en/namespaces/inkscape/
src/pop_tunein.py
| 169| ••••••••••••••••••••••••••••••••••••"http://opml.radiotime.com/Browse.ashx?c=")
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://opml.radiotime.com/Browse.ashx?c= (HTTP Error: 404)
src/pop_tunein.py
| 390| ••••••••url•=•"http://opml.radiotime.com/Search.ashx?query=%s"•%\
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://opml.radiotime.com/Search.ashx?query=%s (HTTP Error: 404)
data/PlaylistEditWidget.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
src/mpris.py
|  81| ••••'http://www.freedesktop.org/standards/dbus/1.0/introspect.dtd'>
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://specifications.freedesktop.org/dbus/1.0/introspect.dtd
data/QueuePopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/RadioPopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/NextPopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|   2| <!--•Created•with•Inkscape•(http://www.inkscape.org/)•-->
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://inkscape.org/en/
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|   6| •••xmlns:cc="http://creativecommons.org/ns#"
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://labs.creativecommons.org/demos/ns/
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|  10| •••xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd (HTTP Error: 404)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|  11| •••xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://inkscape.org/en/namespaces/inkscape/
data/DeviceManagerWidget.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ArtistView.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ToolbarEnd.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ToolbarPlayback.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ToolbarInfo.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/RadiosView.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/MiniPlayer.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/PlaylistEditView.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
.travis.yml
|   5| •-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:0.8•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-quickstart•--ci;•coala-ci"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://github.com/jayvdb/coala-quickstart@gh_39 (HTTP Error: 404)
data/TuneinPopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/Unicode.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/Shortcuts.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ArtistInfo.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/InfoContent.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/PlaylistsManagerView.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/Appmenu.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ArtworkSearch.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ArtworkSearch.ui
| 241| ••••••••••••<property•name="uri">https://console.developers.google.com/apis/</property>
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://console.developers.google.com/apis/ (HTTP Error: 404)
src/downloader.py
|  81| ••••••••••••f•=•Gio.File.new_for_uri("https://www.googleapis.com/"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://www.googleapis.com/ (HTTP Error: 404)
data/SettingsDialog.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/SettingsDialog.ui
| 909| ••••••••••••••••••••<property•name="uri">https://console.developers.google.com/apis/</property>
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://console.developers.google.com/apis/ (HTTP Error: 404)
data/PlaylistsManagerWidget.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/LastfmPopover.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/InternalSearchRow.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
data/ToolbarTitle.ui
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
src/web_youtube.py
|  67| ••••••••••••return•"https://www.youtube.com/watch?v=%s"•%•yid
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://www.youtube.com/watch?v=%s (HTTP Error: 404)
src/web_youtube.py
|  96| ••••••••••••f•=•Gio.File.new_for_uri("https://www.googleapis.com/youtube/v3/"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://www.googleapis.com/youtube/v3/ (HTTP Error: 404)
Executing section python...
src/selectionlist.py
| 392| ••••••••••••••••••••••••••••••••string,
| 393| ••••••••••••••••••••••••••••••••self.__get_icon_name(value[0])])
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/database_upgrade.py
|  59| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/database_upgrade.py
|  66| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/pop_externals.py
| 128| ••••••••••••••••••••••••••••••••track.artist,•track.title,
| 129| ••••••••••••••••••••••••••••••••seconds_to_string(track.duration)))
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/pop_externals.py
| 132| ••••••••••••••••••••••••••••••••seconds_to_string(track.duration)))
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/charts_itunes.py
| 190| ••••••••••••••••return
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/charts_itunes.py
| 216| ••••••••••••••••return
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/search_item.py
|  19| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
save/mpd.py
|1417| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/utils.py
|  36| ••••••••"""
|  37| ••••••••••••Return•string•without•accents
|  38| ••••••••••••@param•string•as•str
|  39| ••••••••••••@return•str
|  40| ••••••••"""
|  41| ••••••••nfkd_form•=•unicodedata.normalize('NFKD',•string)
|  42| ••••••••return•u"".join([c•for•c•in•nfkd_form•if•not•unicodedata.combining(c)])
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/lastfm.py
| 375| ••••••••••••••••print("LastFM::__populate_loved_tracks:•%s"•%•e)
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/objects.py
|  24| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/view_device.py
|  26| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/charts_spotify.py
|  85| ••••••••••••••••return
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/search_spotify.py
|  23| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/codecs.py
|  19| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/mpris.py
|  24| class•Server:
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/mpris.py
| 385| ••••••••••••••••••••••••••••••••Lp().player.volume),•},
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/sync_mtp.py
|  28| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/sync_mtp.py
| 248| •••••••••••••••••••••••••••••••••False,
| 249| •••••••••••••••••••••••••••••••••Gio.FileCreateFlags.REPLACE_DESTINATION,
| 250| •••••••••••••••••••••••••••••••••None))
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/widgets_track.py
|  27| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/container.py
|  34| ••••"""
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/widgets_device.py
|  58| •••••••••••••••••••••••••••••••••••••••••••••••"gstreamer-plugins-ugly"))
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/player.py
| 373| ••••••••••••••••••••••••••••••••••••"rb"))
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/widgets_playlist.py
| 432| •••••••••••••••set(Lp().player.get_user_playlist_ids())):
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/widgets_playlist.py
| 686| ••••••••••••••••••••••••••••••••'user-trash-symbolic',•playlist[0]])
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
src/widgets_playlist.py
| 975| ••••••••••••••••••••••••••••••••"<b>%s</b>\n%s"•%•(
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
Executing section markdown...
README.md
|   1| #Lollypop
|   2| 
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|   5| 
README.md
|   7| For•users:•http://gnumdk.github.io/lollypop-web
|   8| FAQ:•https://github.com/gnumdk/lollypop/wiki
|   9| 
|  10| For•translators:•https://www.transifex.com/projects/p/lollypop/
README.md
|  12| It•provides:
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  30| ##Depends•on
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  45| ##Building•from•git
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  54| In•case•you•want•the•integration•with•[Last.fm](http://last.fm)•to•work•you•need•to•install•`pylast`
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  60| ###•On•Debian•(Jessie)
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  70| Instead•of•`make•install`•you•might•want•to•use•`checkinstall`
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  74| ```
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
README.md
|  54| In•case•you•want•the•integration•with•[Last.fm](http://last.fm)•to•work•you•need•to•install•`pylast`
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
README.md
|  64| #•apt-get•install•autoconf•libglib2.0-dev•intltool•yelp-tools•libgirepository1.0-dev•libgtk-3-dev
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (97 > 79)
README.md
|  75| This•will•allow•you•to•uninstall•Lollypop•as•a•package,•for•example•with•`apt-get•uninstall•lollypop`.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (102 > 79)
Executing section css...
data/application.css
|   1| *•{
|    | [NORMAL] CSSLintBear:
|    | The universal selector (*) is known to be slow. (universal-selector)
data/application.css
|   2| ••••outline-width:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  11| ••••••••background-color:•shade(@theme_selected_bg_color,•0.9);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 11, col 33. (errors)
data/application.css
|  11| ••••••••background-color:•shade(@theme_selected_bg_color,•0.9);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application.css
|  12| ••••••••color:•@theme_selected_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_fg_color' at line 12, col 16. (errors)
data/application.css
|  16| ••••background-color:•alpha(@theme_fg_color,•0.05);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
|  16| ••••background-color:•alpha(@theme_fg_color,•0.05);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 16, col 29. (errors)
data/application.css
|  17| ••••color:•@theme_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_fg_color' at line 17, col 12. (errors)
data/application.css
|  20| treeview.separator•{
|    | [NORMAL] CSSLintBear:
|    | Element (treeview.separator) is overqualified, just use .separator without element name. (overqualified-elements)
data/application.css
|  21| ••••color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
|  21| ••••color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 21, col 18. (errors)
data/application.css
|  24| treeview•.image:selected{
|    | [NORMAL] CSSLintBear:
|    | Rule is empty. (empty-rules)
data/application.css
|  25| ••••color:•@theme_selected_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_fg_color' at line 25, col 12. (errors)
data/application.css
|  28| Gtk.ListBoxRow•.loved-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
|  35| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
|  35| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 35, col 22. (errors)
data/application.css
|  38| Gtk.ListBoxRow•.menu-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
|  45| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
|  45| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 45, col 22. (errors)
data/application.css
|  48| popover.background•separator•{
|    | [NORMAL] CSSLintBear:
|    | Element (popover.background) is overqualified, just use .background without element name. (overqualified-elements)
data/application.css
|  49| ••••margin:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  53| ••••box-shadow:•1px•1px•5px•5px•alpha(black,•0.4);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(black , 0.4)'. (known-properties)
data/application.css
|  57| ••••background-color:•shade(@theme_bg_color,•1.2);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application.css
|  57| ••••background-color:•shade(@theme_bg_color,•1.2);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 57, col 29. (errors)
data/application.css
|  58| ••••border:•1px•solid•@theme_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 58, col 23. (errors)
data/application.css
|  61| .selected•{
|    | [NORMAL] CSSLintBear:
|    | Rule is empty. (empty-rules)
data/application.css
|  62| ••••color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 62, col 12. (errors)
data/application.css
|  69| .lollypop-title•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
|  72| ••••padding:•0px•12px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  77| ••••padding:•0px•12px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  89| .header-borders•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
|  90| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
|  90| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 90, col 29. (errors)
data/application.css
|  94| ••••border-top-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  95| ••••border-bottom-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  96| ••••border-top-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
|  97| ••••background-color:•@theme_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_bg_color' at line 97, col 23. (errors)
data/application.css
|  98| ••••box-shadow:•1px•1px•8px•1px•alpha(black,•0.3);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(black , 0.3)'. (known-properties)
data/application.css
| 102| ••••border:•1px•solid•alpha(@theme_bg_color,•0);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(null)'. (known-properties)
data/application.css
| 102| ••••border:•1px•solid•alpha(@theme_bg_color,•0);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 102, col 29. (errors)
data/application.css
| 104| ••••border-top-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 105| ••••border-top-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 108| .header:hover•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 109| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
| 109| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 109, col 29. (errors)
data/application.css
| 111| ••••border-top-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 112| ••••border-top-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 113| ••••background-color:•shade(@theme_bg_color,•0.95);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application.css
| 113| ••••background-color:•shade(@theme_bg_color,•0.95);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 113, col 29. (errors)
data/application.css
| 117| ••••color:•alpha(@theme_fg_color,•0.7);•
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 117, col 18. (errors)
data/application.css
| 117| ••••color:•alpha(@theme_fg_color,•0.7);•
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
| 120| .up-btn•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 121| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
| 121| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 121, col 29. (errors)
data/application.css
| 123| ••••border-bottom-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 124| ••••border-bottom-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 125| ••••min-height:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 129| .cover-frame•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 130| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
| 130| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 130, col 29. (errors)
data/application.css
| 131| ••••background-color:•shade(@theme_bg_color,•1.5);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application.css
| 131| ••••background-color:•shade(@theme_bg_color,•1.5);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 131, col 29. (errors)
data/application.css
| 137| ••••border-left:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
| 137| ••••border-left:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 137, col 34. (errors)
data/application.css
| 138| ••••border-right:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 138, col 35. (errors)
data/application.css
| 138| ••••border-right:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
| 141| .small-cover-frame•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 143| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application.css
| 143| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 143, col 29. (errors)
data/application.css
| 146| .small-cover-web•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 148| ••••border:•1px•solid•alpha(red,•0.5);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(red , 0.5)'. (known-properties)
data/application.css
| 151| .cover-frame-web•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 152| ••••border-color:•alpha(red,•0.3);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(red , 0.3)'. (known-properties)
data/application.css
| 153| ••••background-color:•alpha(red,•0.3);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(red , 0.3)'. (known-properties)
data/application.css
| 156| .cover-frame-selected•{
|    | [NORMAL] CSSLintBear:
|    | Rule is empty. (empty-rules)
data/application.css
| 157| ••••border-color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 157, col 19. (errors)
data/application.css
| 158| ••••background-color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 158, col 23. (errors)
data/application.css
| 161| .artwork-icon•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 168| .rounded-icon•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 178| .rounded-icon-small•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 188| .squared-icon•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 198| .fast-scroll-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 198| .fast-scroll-button•{
|    | [NORMAL] CSSLintBear:
|    | The properties padding-top, padding-bottom, padding-left, padding-right can be replaced by padding. (shorthand)
data/application.css
| 199| ••••background-color:•@theme_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_bg_color' at line 199, col 23. (errors)
data/application.css
| 201| ••••border-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 207| ••••padding-top:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 208| ••••padding-bottom:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 212| ••••padding:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 215| .no-border•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 222| ••••color:•@theme_selected_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_fg_color' at line 222, col 12. (errors)
data/application.css
| 223| ••••background-color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 223, col 23. (errors)
data/application.css
| 227| ••••background-image:•-gtk-gradient•(linear,
|    | [NORMAL] CSSLintBear:
|    | Expected (<bg-image>#) but found '-gtk-gradient'. (known-properties)
data/application.css
| 227| ••••background-image:•-gtk-gradient•(linear,
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 227, col 37. (errors)
data/application.css
| 236| ••••background-image:•-gtk-gradient•(linear,
|    | [NORMAL] CSSLintBear:
|    | Expected (<bg-image>#) but found '-gtk-gradient'. (known-properties)
data/application.css
| 236| ••••background-image:•-gtk-gradient•(linear,
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 236, col 37. (errors)
data/application.css
| 248| .trackrow•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 249| ••••padding:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 254| .trackrow:hover•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 256| »   background-color:•alpha(@theme_fg_color,•0.05);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
| 256| »   background-color:•alpha(@theme_fg_color,•0.05);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 256, col 26. (errors)
data/application.css
| 260| .trackrow:selected•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 262| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
| 262| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 262, col 26. (errors)
data/application.css
| 266| .trackrowplaying•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 268| ••••padding:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 269| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 269, col 26. (errors)
data/application.css
| 269| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
| 285| »   border-color:•alpha(#000000,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(#000000 , 0.1)'. (known-properties)
data/application.css
| 300| »   border-color:•alpha(#000000,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(#000000 , 0.1)'. (known-properties)
data/application.css
| 303| .trackrow•.loved-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 309| .trackrow•.menu-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 324| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 324, col 22. (errors)
data/application.css
| 324| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 328| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 328| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 328, col 22. (errors)
data/application.css
| 332| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 332, col 22. (errors)
data/application.css
| 332| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 337| »   background-color:•alpha(@theme_fg_color,•0.03);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application.css
| 337| »   background-color:•alpha(@theme_fg_color,•0.03);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 337, col 26. (errors)
data/application.css
| 342| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 342| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 342, col 22. (errors)
data/application.css
| 347| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 347| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 347, col 22. (errors)
data/application.css
| 351| .menu-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 351| .menu-button•{
|    | [NORMAL] CSSLintBear:
|    | The properties padding-top, padding-bottom, padding-left, padding-right can be replaced by padding. (shorthand)
data/application.css
| 357| »   padding-top:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 358| »   padding-bottom:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 371| ••••border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 371, col 25. (errors)
data/application.css
| 371| ••••border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 375| .loved-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application.css
| 377| »   padding-top:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 378| »   padding-bottom:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application.css
| 384| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application.css
| 384| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 384, col 22. (errors)
data/application-legacy.css
|   2| »   outline-width:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
|  11| ••••••••background-color:•shade(@theme_selected_bg_color,•0.9);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 11, col 33. (errors)
data/application-legacy.css
|  11| ••••••••background-color:•shade(@theme_selected_bg_color,•0.9);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application-legacy.css
|  12| ••••••••color:•@theme_selected_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_fg_color' at line 12, col 16. (errors)
data/application-legacy.css
|  16| ••••background-color:•alpha(@theme_fg_color,•0.05);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
|  16| ••••background-color:•alpha(@theme_fg_color,•0.05);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 16, col 29. (errors)
data/application-legacy.css
|  17| ••••color:•@theme_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_fg_color' at line 17, col 12. (errors)
data/application-legacy.css
|  20| GtkTreeView.separator•{
|    | [NORMAL] CSSLintBear:
|    | Element (GtkTreeView.separator) is overqualified, just use .separator without element name. (overqualified-elements)
data/application-legacy.css
|  21| ••••color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 21, col 18. (errors)
data/application-legacy.css
|  21| ••••color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
|  25| ••••color:•alpha(@theme_fg_color,•0.8);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 25, col 18. (errors)
data/application-legacy.css
|  25| ••••color:•alpha(@theme_fg_color,•0.8);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
|  29| ••••color:•alpha(@theme_fg_color,•0.6);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 29, col 18. (errors)
data/application-legacy.css
|  29| ••••color:•alpha(@theme_fg_color,•0.6);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
|  32| GtkTreeView•.image:selected{
|    | [NORMAL] CSSLintBear:
|    | Rule is empty. (empty-rules)
data/application-legacy.css
|  33| ••••color:•@theme_selected_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_fg_color' at line 33, col 12. (errors)
data/application-legacy.css
|  36| Gtk.ListBoxRow•.loved-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
|  43| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 43, col 22. (errors)
data/application-legacy.css
|  43| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
|  46| Gtk.ListBoxRow•.menu-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
|  53| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
|  53| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 53, col 22. (errors)
data/application-legacy.css
|  57| ••••box-shadow:•1px•1px•5px•5px•alpha(black,•0.4);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(black , 0.4)'. (known-properties)
data/application-legacy.css
|  61| ••••background-color:•shade(@theme_bg_color,•1.2);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application-legacy.css
|  61| ••••background-color:•shade(@theme_bg_color,•1.2);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 61, col 29. (errors)
data/application-legacy.css
|  62| ••••border:•1px•solid•@theme_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 62, col 23. (errors)
data/application-legacy.css
|  65| .selected•{
|    | [NORMAL] CSSLintBear:
|    | Rule is empty. (empty-rules)
data/application-legacy.css
|  66| ••••color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 66, col 12. (errors)
data/application-legacy.css
|  73| .lollypop-title•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
|  76| ••••padding:•0px•12px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
|  81| ••••padding:•0px•12px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
|  93| .header-borders•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
|  94| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application-legacy.css
|  94| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 94, col 29. (errors)
data/application-legacy.css
|  98| ••••border-top-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
|  99| ••••border-bottom-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 100| ••••border-top-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 101| ••••background-color:•@theme_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_bg_color' at line 101, col 23. (errors)
data/application-legacy.css
| 105| ••••border:•1px•solid•alpha(@theme_bg_color,•0);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 105| ••••border:•1px•solid•alpha(@theme_bg_color,•0);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 105, col 29. (errors)
data/application-legacy.css
| 107| ••••border-top-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 108| ••••border-top-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 111| .header:hover•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 112| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 112, col 29. (errors)
data/application-legacy.css
| 112| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application-legacy.css
| 114| ••••border-top-left-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 115| ••••border-top-right-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 116| ••••background-color:•shade(@theme_bg_color,•0.95);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 116, col 29. (errors)
data/application-legacy.css
| 116| ••••background-color:•shade(@theme_bg_color,•0.95);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application-legacy.css
| 120| ••••color:•alpha(@theme_fg_color,•0.7);•
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 120| ••••color:•alpha(@theme_fg_color,•0.7);•
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 120, col 18. (errors)
data/application-legacy.css
| 123| .cover-frame•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 124| ���•••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application-legacy.css
| 124| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 124, col 29. (errors)
data/application-legacy.css
| 125| ••••background-color:•shade(@theme_bg_color,•1.5);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 125, col 29. (errors)
data/application-legacy.css
| 125| ••••background-color:•shade(@theme_bg_color,•1.5);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'shade(null)'. (known-properties)
data/application-legacy.css
| 130| .small-cover-frame•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 132| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 132, col 29. (errors)
data/application-legacy.css
| 132| ••••border:•1px•solid•shade(@theme_bg_color,•0.7);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'shade(null)'. (known-properties)
data/application-legacy.css
| 135| .small-cover-web•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 137| ••••border:•1px•solid•alpha(red,•0.5);
|    | [NORMAL] CSSLintBear:
|    | Expected end of value but found 'alpha(red , 0.5)'. (known-properties)
data/application-legacy.css
| 140| .cover-frame-web•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 141| ••••border-color:•alpha(red,•0.3);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(red , 0.3)'. (known-properties)
data/application-legacy.css
| 142| ••••background-color:•alpha(red,•0.3);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(red , 0.3)'. (known-properties)
data/application-legacy.css
| 145| .cover-frame-selected•{
|    | [NORMAL] CSSLintBear:
|    | Rule is empty. (empty-rules)
data/application-legacy.css
| 146| ••••border-color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 146, col 19. (errors)
data/application-legacy.css
| 147| ••••background-color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 147, col 23. (errors)
data/application-legacy.css
| 150| .artwork-icon•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 157| .rounded-icon•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 167| .rounded-icon-small•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 177| .squared-icon•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 187| .fast-scroll-button•{
|    | [NORMAL] CSSLintBear:
|    | The properties padding-top, padding-bottom, padding-left, padding-right can be replaced by padding. (shorthand)
data/application-legacy.css
| 187| .fast-scroll-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 188| ••••background-color:•@theme_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_bg_color' at line 188, col 23. (errors)
data/application-legacy.css
| 190| ••••border-radius:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 196| ••••padding-top:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 197| ••••padding-bottom:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 201| ••••padding:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 206| ••••color:•@theme_selected_fg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_fg_color' at line 206, col 12. (errors)
data/application-legacy.css
| 207| ••••background-color:•@theme_selected_bg_color;
|    | [MAJOR] CSSLintBear:
|    | Unexpected token '@theme_selected_bg_color' at line 207, col 23. (errors)
data/application-legacy.css
| 211| ••••background-image:•-gtk-gradient•(linear,
|    | [NORMAL] CSSLintBear:
|    | Expected (<bg-image>#) but found '-gtk-gradient'. (known-properties)
data/application-legacy.css
| 211| ••••background-image:•-gtk-gradient•(linear,
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 211, col 37. (errors)
data/application-legacy.css
| 220| ••••background-image:•-gtk-gradient•(linear,
|    | [NORMAL] CSSLintBear:
|    | Expected (<bg-image>#) but found '-gtk-gradient'. (known-properties)
data/application-legacy.css
| 220| ••••background-image:•-gtk-gradient•(linear,
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 220, col 37. (errors)
data/application-legacy.css
| 232| .trackrow•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 233| ••••padding:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 238| .trackrow:hover•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 240| ••••outline-radius:•5px;
|    | [NORMAL] CSSLintBear:
|    | Unknown property 'outline-radius'. (known-properties)
data/application-legacy.css
| 241| »   background-color:•alpha(@theme_fg_color,•0.05);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 241| »   background-color:•alpha(@theme_fg_color,•0.05);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 241, col 26. (errors)
data/application-legacy.css
| 245| .trackrow:selected•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 247| ••••outline-radius:•5px;
|    | [NORMAL] CSSLintBear:
|    | Unknown property 'outline-radius'. (known-properties)
data/application-legacy.css
| 248| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 248| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 248, col 26. (errors)
data/application-legacy.css
| 252| .trackrowplaying•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 254| ••••outline-radius:•5px;
|    | [NORMAL] CSSLintBear:
|    | Unknown property 'outline-radius'. (known-properties)
data/application-legacy.css
| 255| ••••padding:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 256| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 256| »   background-color:•alpha(@theme_fg_color,•0.07);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 256, col 26. (errors)
data/application-legacy.css
| 272| »   border-color:•alpha(#000000,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(#000000 , 0.1)'. (known-properties)
data/application-legacy.css
| 287| »   border-color:•alpha(#000000,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(#000000 , 0.1)'. (known-properties)
data/application-legacy.css
| 290| .trackrow•.loved-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 296| .trackrow•.menu-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 311| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 311, col 22. (errors)
data/application-legacy.css
| 311| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 315| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 315| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 315, col 22. (errors)
data/application-legacy.css
| 319| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 319, col 22. (errors)
data/application-legacy.css
| 319| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 324| »   background-color:•alpha(@theme_fg_color,•0.03);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 324| »   background-color:•alpha(@theme_fg_color,•0.03);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 324, col 26. (errors)
data/application-legacy.css
| 329| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 329, col 22. (errors)
data/application-legacy.css
| 329| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 334| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 334, col 22. (errors)
data/application-legacy.css
| 334| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 338| .menu-button•{
|    | [NORMAL] CSSLintBear:
|    | The properties padding-top, padding-bottom, padding-left, padding-right can be replaced by padding. (shorthand)
data/application-legacy.css
| 338| .menu-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 342| »   padding-top:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 343| »   padding-bottom:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 356| ••••border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 356, col 25. (errors)
data/application-legacy.css
| 356| ••••border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 360| .loved-button•{
|    | [NORMAL] CSSLintBear:
|    | Rule doesn't have all its properties in alphabetical order. (order-alphabetical)
data/application-legacy.css
| 362| »   padding-top:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 363| »   padding-bottom:•0px;
|    | [NORMAL] CSSLintBear:
|    | Values of 0 shouldn't have units specified. (zero-units)
data/application-legacy.css
| 369| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [NORMAL] CSSLintBear:
|    | Expected (<color>{1,4}) but found 'alpha(null)'. (known-properties)
data/application-legacy.css
| 369| »   border-color:•alpha(@theme_fg_color,•0.1);
|    | [MAJOR] CSSLintBear:
|    | Expected RBRACE at line 369, col 22. (errors)
Executing section xml...
data/RadiosView.ui
|  58| ••••••••••••<property•name="tooltip_text"•translatable="yes">Search•in•TuneIn</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/org.gnome.Lollypop.gschema.xml
|  47| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  52| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  57| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  71| ••••••••••••<summary></summary>
|  72| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  82| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  87| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  92| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  97| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 102| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 107| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 127| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 137| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 142| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 147| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 152| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 157| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 162| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 167| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 172| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 177| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 182| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 187| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 192| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 202| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 217| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 222| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 227| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 232| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 237| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 242| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 247| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 252| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 257| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 262| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 267| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
| 272| ••••••••••••<description></description>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/org.gnome.Lollypop.gschema.xml
|  23| ••••<schema•path="/org/gnome/Lollypop/"•id="org.gnome.Lollypop"•gettext-domain="lollypop">
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/org.gnome.Lollypop.gschema.xml
| 112| ••••••••••••<description>Pulseaudio•only.•Example:•alsa_output.pci-0000_00_14.2.analog-stereo.•Command•to•get•outputs:•$•pacmd•list-sinks|grep•'name:'</description>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (164 > 79)
data/org.gnome.Lollypop.gschema.xml
| 122| ••••••••••••<description>Reset•this•value•will•reset•the•database,•popular•albums•will•be•restored</description>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (112 > 79)
data/org.gnome.Lollypop.gschema.xml
| 181| ••••••••••••<summary>Disable•the•use•of•client•side•window•decorations•(headerbar)</summary>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
data/org.gnome.Lollypop.gschema.xml
| 197| ••••••••••••<description>Ex:•The•Beatles•sorted•as•Beatles.•Resetting•database•needed.</description>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/SelectionList.ui
|  22| ••••<signal•name="button-press-event"•handler="_on_button_press_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/SelectionList.ui
|  23| ••••<signal•name="button-release-event"•handler="_on_button_release_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (89 > 79)
data/SearchPopover.ui
|  27| ••••••••<signal•name="search-changed"•handler="_on_search_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/SearchPopover.ui
|  59| ••••••••••••<property•name="tooltip_text"•translatable="yes">Create•a•new•playlist•based•on•search</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (109 > 79)
data/SearchPopover.ui
|  97| ••••••••••••<property•name="label"•translatable="yes">Search•on•the•web</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/RadioPopover.ui
|  46| ••••••••<property•name="tooltip_text"•translatable="yes">Select•a•local•file</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/RadioPopover.ui
| 100| ••••••••<property•name="tooltip_text"•translatable="yes">Select•a•local•file</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/RadioPopover.ui
| 128| ••••••••<property•name="label"•translatable="yes">Select•a•logo••for•this•radio</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/RadioPopover.ui
| 163| ••••••••<property•name="tooltip_text"•translatable="yes">Select•a•local•file</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/RadioPopover.ui
| 246| ••••••••••••<signal•name="clicked"•handler="_on_btn_add_modify_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/RadioPopover.ui
| 258| ••••••••••••<signal•name="clicked"•handler="_on_btn_delete_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/ArtistInfo.ui
|  62| ••••••••••••••••••••••••<signal•name="map"•handler="_on_map_lastfm"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/ArtistInfo.ui
|  63| ••••••••••••••••••••••••<signal•name="unmap"•handler="_on_child_unmap"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ArtistInfo.ui
|  88| ••••••••••••••••••••••••<signal•name="map"•handler="_on_map_wikipedia"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ArtistInfo.ui
|  89| ••••••••••••••••••••••••<signal•name="unmap"•handler="_on_child_unmap"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ArtistInfo.ui
| 115| ••••••••••••••••••••••••<signal•name="map"•handler="_on_map_lyrics"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/ArtistInfo.ui
| 116| ••••••••••••••••••••••••<signal•name="unmap"•handler="_on_child_unmap"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ArtistInfo.ui
| 141| ••••••••••••••••••••••••<signal•name="map"•handler="_on_map_duck"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/ArtistInfo.ui
| 142| ••••••••••••••••••••••••<signal•name="unmap"•handler="_on_child_unmap"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ArtistInfo.ui
| 185| ••••••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/ArtistInfo.ui
| 186| ••••••••••••<signal•name="button-release-event"•handler="_on_button_release"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (91 > 79)
data/ArtistInfo.ui
| 206| »   ••••<property•name="tooltip_text"•translatable="yes">Go•to•current•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/ArtistInfo.ui
| 215| ••••••••••••<signal•name="clicked"•handler="_on_jump_button_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/SettingsDialog.ui
|  43| ••••••••<signal•name="state-set"•handler="_update_party_mix_setting"���swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/SettingsDialog.ui
|  69| ••••••••<signal•name="value-changed"•handler="_update_mix_duration_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/SettingsDialog.ui
|  97| ••••••••<property•name="label"•translatable="yes">Mix•duration•in•seconds</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/SettingsDialog.ui
| 113| ••••<signal•name="key-release-event"•handler="_on_key_release_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/SettingsDialog.ui
| 136| ••••••••••••••••<property•name="label"•translatable="yes">Use•dark•theme•variant</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (91 > 79)
data/SettingsDialog.ui
| 150| ••••••••••••••••<signal•name="state-set"•handler="_update_ui_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/SettingsDialog.ui
| 162| ••••••••••••••••<property•name="label"•translatable="yes">Show•genres</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/SettingsDialog.ui
| 176| ••••••••••••••••<signal•name="state-set"•handler="_update_genres_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/SettingsDialog.ui
| 188| ••••••••••••••••<property•name="label"•translatable="yes">Show•compilations•in•albums•view</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/SettingsDialog.ui
| 200| ••••••••••••••••<signal•name="state-set"•handler="_update_compilations_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (94 > 79)
data/SettingsDialog.ui
| 212| ••••••••••••••••<property•name="label"•translatable="yes">Albums•cover•size</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/SettingsDialog.ui
| 227| ••••••••••••••••<signal•name="value-changed"•handler="_update_coversize"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/SettingsDialog.ui
| 239| ••••••••••••••••<property•name="label"•translatable="yes">Show•artist•artwork</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/SettingsDialog.ui
| 251| ••••••••••••••••<signal•name="state-set"•handler="_update_artwork_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (89 > 79)
data/SettingsDialog.ui
| 263| ••••••••••••••••<property•name="label"•translatable="yes">Order•albums•by</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/SettingsDialog.ui
| 281| ••••••••••••••••<signal•name="changed"•handler="_update_orderby_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/SettingsDialog.ui
| 294| ••••••••••••<property•name="tooltip_text"•translatable="yes">Configure•lollypop•appearance</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/SettingsDialog.ui
| 317| ••••••••••••••••<property•name="label"•translatable="yes">Auto•update•music</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/SettingsDialog.ui
| 330| ••••••••••••••••<signal•name="state-set"•handler="_update_scan_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/SettingsDialog.ui
| 343| ••••••••••••••••<signal•name="state-set"•handler="_update_background_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
data/SettingsDialog.ui
| 355| ••••••••••••••••<property•name="label"•translatable="yes">Restore•state•on•startup</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/SettingsDialog.ui
| 367| •••••••••���••••••<property•name="label"•translatable="yes">Continue•playback•when•closed</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (98 > 79)
data/SettingsDialog.ui
| 380| ••••••••••••••••<signal•name="state-set"•handler="_update_state_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/SettingsDialog.ui
| 403| ••••••••••••••••<property•name="events">GDK_ENTER_NOTIFY_MASK•|•GDK_STRUCTURE_MASK</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/SettingsDialog.ui
| 404| ••••••••••••••••<property•name="tooltip_text"•translatable="yes">Long•press•to•show•options</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (102 > 79)
data/SettingsDialog.ui
| 406| ••••••••••••••••<signal•name="state-set"•handler="_update_mix_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/SettingsDialog.ui
| 418| ••••••••••••••••<property•name="label"•translatable="yes">Save•changes•to•files</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/SettingsDialog.ui
| 430| ••••••••••••••••<signal•name="state-set"•handler="_update_artwork_tags"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/SettingsDialog.ui
| 442| ••••••••••••••••<property•name="label"•translatable="yes">Preview•tracks•on</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/SettingsDialog.ui
| 458| ••••••••••••••••<signal•name="changed"•handler="_on_preview_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/SettingsDialog.ui
| 459| ••••••••••••••••<signal•name="query-tooltip"•handler="_on_preview_query_tooltip"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (95 > 79)
data/SettingsDialog.ui
| 475| ••••••••••••<property•name="tooltip_text"•translatable="yes">Configure•lollypop•behaviour</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/SettingsDialog.ui
| 524| ••••••••••••••••••••<property•name="icon_name">media-optical-cd-audio-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (89 > 79)
data/SettingsDialog.ui
| 606| ••••••••••••••••••••••••••••<property•name="label"•translatable="yes">Reset•database</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (95 > 79)
data/SettingsDialog.ui
| 641| ••••••••••••••••••••••••••••••••<property•name="label"•translatable="yes">The•charts</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (95 > 79)
data/SettingsDialog.ui
| 654| ••••••••••••••••••••••••••••••••<signal•name="state-set"•handler="_update_charts_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (104 > 79)
data/SettingsDialog.ui
| 709| ••••••••••••<property•name="tooltip_text"•translatable="yes">Select•music•folders</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
data/SettingsDialog.ui
| 749| ••••••••••••••••••••<property•name="label"•translatable="yes">Password:</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/SettingsDialog.ui
| 785| ••••••••••••••••••••<property•name="label"•translatable="yes">Connect</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/SettingsDialog.ui
| 790| ••••••••••••••••••••<signal•name="clicked"•handler="_on_test_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/SettingsDialog.ui
| 812| ••••••••••••••••••••<property•name="label"•translatable="yes">You•need•to•install•pylast•and•gi•secret</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (113 > 79)
data/SettingsDialog.ui
| 825| ••••••••••••••••••••<property•name="label"•translatable="yes">Use•Librefm</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/SettingsDialog.ui
| 837| ••••••••••••••••••••<signal•name="state-set"•handler="_update_librefm_setting"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/SettingsDialog.ui
| 879| ••••••••••••••••••••<property•name="label"•translatable="yes">Google•Web•Services•need•a•custom•API•key.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (104 > 79)
data/SettingsDialog.ui
| 894| ••••••••••••••••••••<property•name="placeholder_text">AIzaSyAfXimyn-JsnPzAhhIuxYwgyMrj21Ee7e0</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (104 > 79)
data/SettingsDialog.ui
| 895| ••••••••••••••••••���•<signal•name="changed"•handler="_on_cs_api_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/SettingsDialog.ui
| 904| ••••••••••••••••••••<property•name="label"•translatable="yes">API•key</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/SettingsDialog.ui
| 909| ••••••••••••••••••••<property•name="uri">https://console.developers.google.com/apis/</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (95 > 79)
data/SettingsDialog.ui
| 920| ••••••••••••••••••••<property•name="label"•translatable="yes">You•need•to•enable•"Custom•Search•API"•
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/SettingsDialog.ui
| 964| ••••••••••••<property•name="tooltip_text"•translatable="yes">Configure•Last.fm•credentials</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/RatingWidget.ui
|  13| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  14| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  15| •••���••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  34| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  35| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  36| ••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  55| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  56| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  57| ••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  76| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  77| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  78| ••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  97| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  98| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
|  99| ••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
| 118| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
| 119| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/RatingWidget.ui
| 120| ••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/Unicode.ui
|  17| ••••••••<property•name="label"•translatable="yes">Lollypop•isn't•designed•to•work•without•an•unicode•locale.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (108 > 79)
data/ExternalSearchRow.ui
|  77| ••••••••<property•name="tooltip_text"•translatable="yes">Save•into•collection</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/AlbumDetailedWidget.ui
|  70| ••••••••••••••••<signal•name="clicked"•handler="_on_context_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/AlbumDetailedWidget.ui
| 147| ••••••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/AlbumDetailedWidget.ui
| 148| ••••••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/AlbumDetailedWidget.ui
| 173| ••••••••••••••••••••<signal•name="button-press-event"•handler="_on_play_press_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/AlbumDetailedWidget.ui
| 174| •••���••••••••••••••••<signal•name="realize"•handler="_on_eventbox_realize"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/AlbumDetailedWidget.ui
| 178| ••••••••••••••••••••••••<property•name="tooltip_text"•translatable="yes">Play</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/AlbumDetailedWidget.ui
| 180| ••••••••••••••••••••••••<property•name="icon_name">media-playback-start-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (91 > 79)
data/AlbumDetailedWidget.ui
| 200| ••••••••••••••••••••••••<signal•name="button-press-event"•handler="_on_artwork_press_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (106 > 79)
data/AlbumDetailedWidget.ui
| 201| ••••••••••••••••••••••••<signal•name="realize"•handler="_on_eventbox_realize"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
data/AlbumDetailedWidget.ui
| 205| ••••••••••••••••••••••••••••<property•name="tooltip_text"•translatable="yes">Change•artwork</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (102 > 79)
data/AlbumDetailedWidget.ui
| 207| ••••••••••••••••••••••••••••<property•name="icon_name">image-x-generic-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/AlbumDetailedWidget.ui
| 220| ••••••••••••••••••••••••<signal•name="button-press-event"•handler="_on_action_press_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (105 > 79)
data/AlbumDetailedWidget.ui
| 221| ••••••••••••••••••••••••<signal•name="realize"•handler="_on_eventbox_realize"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
data/AlbumDetailedWidget.ui
| 226| ••••••••••••••••••••••••••••<property•name="icon_name">list-add-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/NextPopover.ui
| 103| ••••••••<signal•name="button-release-event"•handler="_on_button_release"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/NextPopover.ui
| 104| ••••••••<signal•name="enter-notify-event"•handler="_on_button_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/NextPopover.ui
| 105| ••••••••<signal•name="leave-notify-event"•handler="_on_button_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (90 > 79)
data/Appmenu.ui
|  27| ••••••••<attribute•name="label"•translatable="yes">_Keyboard•Shortcuts</attribute>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/DeviceManagerWidget.ui
| 258| ••••••••<signal•name="state-set"•handler="_on_normalize_state_set"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/DeviceManagerView.ui
|  40| ••••••••••••<property•name="tooltip_text"•translatable="yes">Synchronize•your•device•with•these•playlists</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (116 > 79)
data/DeviceManagerView.ui
|  61| ••••••••••••<signal•name="changed"•handler="_on_memory_combo_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/FullScreen.ui
| 141| ••••••••••••<signal•name="clicked"•handler="_on_prev_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/FullScreen.ui
| 156| ••••••••••••<signal•name="clicked"•handler="_on_play_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/FullScreen.ui
| 171| ••••••••••••<signal•name="clicked"•handler="_on_next_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/FullScreen.ui
| 227| ••••••••���•••<signal•name="button-press-event"•handler="_on_progress_press_button"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (96 > 79)
data/FullScreen.ui
| 228| ••••••••••••<signal•name="button-release-event"•handler="_on_progress_release_button"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/ArtworkSearch.ui
|  52| ••••••••<property•name="tooltip_text"•translatable="yes">Select•a•local•file</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/ArtworkSearch.ui
|  89| ••••••••<signal•name="search-changed"•handler="_on_search_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/ArtworkSearch.ui
| 147| ••••••••••••••••<signal•name="clicked"•handler="_on_reset_confirm"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/ArtworkSearch.ui
| 195| ••••••••<signal•name="clicked"•handler="_on_settings_button_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ArtworkSearch.ui
| 221| ••••••••••••<property•name="label"•translatable="yes">Lollypop•uses•"Google•Custom•Search•API"•to•search•images•on•the•web.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (123 > 79)
data/ArtworkSearch.ui
| 241| ••••••••••••<property•name="uri">https://console.developers.google.com/apis/</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/ArtworkSearch.ui
| 264| ••••••••••••<property•name="placeholder_text">AIzaSyAfXimyn-JsnPzAhhIuxYwgyMrj21Ee7e0</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (96 > 79)
data/ArtworkSearch.ui
| 265| ••••••••••••<signal•name="changed"•handler="_on_api_entry_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/PlaylistEditView.ui
|  55| ••••••••••••<signal•name="clicked"•handler="_on_back_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|   3| 
|   4| <svg
|   5| •••xmlns:dc="http://purl.org/dc/elements/1.1/"
|   6| •••xmlns:cc="http://creativecommons.org/ns#"
|   7| •••xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
|   8| •••xmlns:svg="http://www.w3.org/2000/svg"
|   9| •••xmlns="http://www.w3.org/2000/svg"
|  10| •••xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
|  11| •••xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
|  12| •••id="svg7384"
|  13| •••sodipodi:docname="lollypop-symbolic.svg"
|  14| •••version="1.1"
|  15| •••inkscape:version="0.91•r13725"
|  16| •••height="16"
|  17| •••width="16">
|  18| •���<metadata
|  19| •••••id="metadata90">
|  20| ••••<rdf:RDF>
|  21| ••••••<cc:Work
|  22| •••••••••rdf:about="">
|  23| ••••••••<dc:format>image/svg+xml</dc:format>
|  24| ••••••••<dc:type
|  25| •••••••••••rdf:resource="http://purl.org/dc/dcmitype/StillImage"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|  30| ••<sodipodi:namedview
|  31| •••••inkscape:cy="1.5161934"
|  32| •••••pagecolor="#555753"
|  33| •••••borderopacity="1"
|  34| •••••showborder="false"
|  35| •••••inkscape:bbox-paths="false"
|  36| •••••guidetolerance="10"
|  37| •••••inkscape:object-paths="true"
|  38| •••••inkscape:window-width="1920"
|  39| •••••showguides="true"
|  40| •••••inkscape:object-nodes="true"
|  41| •••••inkscape:snap-bbox="true"
|  42| •••••inkscape:pageshadow="2"
|  43| •••••inkscape:guide-bbox="true"
|  44| •••••inkscape:snap-nodes="false"
|  45| •••••bordercolor="#666666"
|  46| •••••objecttolerance="10"
|  47| •••••id="namedview88"
|  48| •••••showgrid="false"
|  49| •••••inkscape:window-maximized="1"
|  50| •••••inkscape:window-x="0"
|  51| •••••inkscape:snap-global="true"
|  52| •••••inkscape:window-y="27"
|  53| •••••gridtolerance="10"
|  54| •••••inkscape:window-height="1016"
|  55| •••••inkscape:snap-to-guides="true"
|  56| •••••inkscape:current-layer="layer9"
|  57| •••••inkscape:snap-bbox-midpoints="false"
|  58| •••••inkscape:zoom="21.891195"
|  59| •••••inkscape:cx="16.250822"
|  60| •••••inkscape:snap-grids="true"
|  61| •••••inkscape:pageopacity="1">
|  62| ••••<inkscape:grid
|  63| •••••••spacingx="1px"
|  64| •••••••spacingy="1px"
|  65| •••••••id="grid4866"
|  66| •••••••empspacing="2"
|  67| •••••••enabled="true"
|  68| •••••••type="xygrid"
|  69| •••••••snapvisiblegridlinesonly="true"
|  70| •••••••visible="true"•/>
|  71| ••</sodipodi:namedview>
|  72| ••<title
|  73| •••••id="title9167">Gnome•Symbolic•Icon•Theme</title>
|  74| ••<defs
|  75| •••••id="defs7386"•/>
|  76| ••<g
|  77| •••••inkscape:label="status"
|  78| •••••transform="translate(-101,-277)"
|  79| •••••inkscape:groupmode="layer"
|  80| •••••id="layer9"
|  81| •••••style="display:inline">
|  82| ••••<rect
|  83| •••••••height="1.3570693"
|  84| •••••••id="rect4906-43-6"
|  85| •••••••rx="0.34707889"
|  86| •••••••ry="0.33926731"
|  87| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|  88| •••••••width="2.0826192"
|  89| •••••••x="103.43639"
|  90| •••••••y="284.35709"•/>
|  91| ••••<rect
|  92| •••••••height="1.3570693"
|  93| •••••••id="rect4906-4-6-6"
|  94| •••••••rx="0.34694117"
|  95| •••••••ry="0.33926731"
|  96| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|  97| •••••••width="2.0823414"
|  98| •••••••x="112.46062"
|  99| •••••••y="284.35709"•/>
| 100| ••••<rect
| 101| •••••••height="1.3727837"
| 102| •••••••id="rect8386"
| 103| •••••••rx="0.34319478"
| 104| •••••••ry="0.34319592"
| 105| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
| 106| •••••••transform="matrix(0.71510951,-0.69901244,0.71510951,0.69901244,0,0)"
| 107| •••••••width="2.0593128"
| 108| •••••••x="-133.17076"
| 109| •••••••y="279.40295"•/>
| 110| ••••<rect
| 111| •••••••height="1.3727837"
| 112| •••••••id="rect8388"
| 113| ••••••���rx="0.34305865"
| 114| •••••••ry="0.34319592"
| 115| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
| 116| •••••••transform="matrix(0.71510951,-0.69901244,0.71510951,0.69901244,0,0)"
| 117| •••••••width="2.0590382"
| 118| •••••••x="-124.24753"
| 119| •••••••y="279.40295"•/>
| 120| ••••<rect
| 121| •••••••height="1.3883203"
| 122| •••••••id="rect8390"
| 123| •••••••rx="0.33926618"
| 124| •••••••ry="0.34708008"
| 125| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
| 126| •••••••transform="matrix(0,-1,1,0,0,0)"
| 127| •••••••width="2.0357397"
| 128| •••••••x="-290.4639"
| 129| •••••••y="108.29552"•/>
| 130| ••••<rect
| 131| •••••••height="1.3883203"
| 132| •••••••id="rect8392"
| 133| •••••••rx="0.33913162"
| 134| •••••••ry="0.34708008"
| 135| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7;"
| 136| •••••••transform="matrix(0,-1,1,0,0,0)"
| 137| •••••••width="2.0354681"
| 138| •••••••x="-281.64285"
| 139| •••••••y="108.29552"•/>
| 140| ••••<rect
| 141| •••••••height="1.3727837"
| 142| •••••••id="rect8394"
| 143| •••••••rx="0.34319478"
| 144| •••••••ry="0.34319592"
| 145| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
| 146| •••••••transform="matrix(-0.71510951,-0.69901244,0.71510951,-0.69901244,0,0)"
| 147| •••••••width="2.0593128"
| 148| •••••••x="-285.58051"
| 149| •••••••y="-128.36601"•/>
| 150| ••••<rect
| 151| •••••••height="1.3727837"
| 152| •••••••id="rect8396"
| 153| •••••••rx="0.34305865"
| 154| •••••••ry="0.34319592"
| 155| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
| 156| •••••••transform="matrix(-0.71510951,-0.69901244,0.71510951,-0.69901244,0,0)"
| 157| •••••••width="2.0590382"
| 158| •••••••x="-276.65729"
| 159| •••••••y="-128.36601"•/>
| 160| ••••<path
| 161| •••••••inkscape:connector-curvature="0"
| 162| •••••••d="m•107.42521,282.69964•0,4.68792•0.42057,0•0.0437,0•c•0.0811,4.5e-4•0.16137,-0.0176•0.23205,-0.0586•l•3.24866,-1.87517•c•0.14419,-0.0807•0.21756,-0.24538•0.21756,-0.41019•0,-0.1648•-0.0734,-0.3296•-0.21756,-0.41021•l•-3.24866,-1.87517•c•-0.0706,-0.0404•-0.1509,-0.0591•-0.23205,-0.0586•l•-0.0437,0•z"
| 163| •••••••id="path3807-1-1-9-38-4"
| 164| •••••••sodipodi:nodetypes="ccccccsccccc"
| 165| •••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:'Bitstream•Vera•Sans';-inkscape-font-specification:'Bitstream•Vera•Sans';text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;text-anchor:start;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"•/>
| 166| ••••<path
| 167| •••••••inkscape:connector-curvature="0"
| 168| •••••••d="m•109,277•c•-4.40886,0•-8,3.59113•-8,8•0,4.40881•3.59114,8•8,8•4.40881,0•8,-3.59119•8,-8•0,-4.40887•-3.59119,-8•-8,-8•z•m•0,1.14286•c•3.79121,0•6.85714,3.06587•6.85714,6.85714•0,3.79121•-3.06593,6.85714•-6.85714,6.85714•-3.79126,0•-6.85714,-3.06593•-6.85714,-6.85714•0,-3.79127•3.06588,-6.85714•6.85714,-6.85714•z"
| 169| •••••••id="path8781"
| 170| •••••••style="color:#bebebe;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:'Andale•Mono';-inkscape-font-specification:Sans;text-indent:0pt;text-align:start;text-decoration:none;text-decoration-line:none;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;stroke:none;stroke-width:0.99817187;marker:none;enable-background:accumulate"•/>
| 171| ••</g>
| 172| ••<g
| 173| •••••inkscape:label="devices"
| 174| •••••transform="translate(-101,-277)"
| 175| •••••inkscape:groupmode="layer"
| 176| •••••id="layer10"•/>
| 177| ••<g
| 178| •••••inkscape:label="apps"
| 179| •••••transform="translate(-101,-277)"
| 180| •••••inkscape:groupmode="layer"
| 181| •••••id="layer11"•/>
| 182| ••<g
| 183| •••••inkscape:label="actions"
| 184| •••••transform="translate(-101,-277)"
| 185| •••••inkscape:groupmode="layer"
| 186| •••••id="layer12"•/>
| 187| ••<g
| 188| •••••inkscape:label="places"
| 189| •••••transform="translate(-101,-277)"
| 190| •••••inkscape:groupmode="layer"
| 191| •••••id="layer13"•/>
| 192| ••<g
| 193| •••••inkscape:label="mimetypes"
| 194| •••••transform="translate(-101,-277)"
| 195| •••••inkscape:groupmode="layer"
| 196| •••••id="layer14"•/>
| 197| ••<g
| 198| •••••inkscape:label="emblems"
| 199| •••••transform="translate(-101,-277)"
| 200| •••••inkscape:groupmode="layer"
| 201| •••••id="layer15"
| 202| •••••style="display:inline"•/>
| 203| ••<g
| 204| •••••inkscape:label="categories"
| 205| •••••transform="translate(-101,-277)"
| 206| •••••inkscape:groupmode="layer"
| 207| •••••id="g4953"
| 208| •••••style="display:inline"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|  87| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
|  96| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 105| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 115| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 125| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 135| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7;"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (199 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 145| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 155| •••••••style="color:#bebebe;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:new;opacity:0.7"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (198 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 162| •••••••d="m•107.42521,282.69964•0,4.68792•0.42057,0•0.0437,0•c•0.0811,4.5e-4•0.16137,-0.0176•0.23205,-0.0586•l•3.24866,-1.87517•c•0.14419,-0.0807•0.21756,-0.24538•0.21756,-0.41019•0,-0.1648•-0.0734,-0.3296•-0.21756,-0.41021•l•-3.24866,-1.87517•c•-0.0706,-0.0404•-0.1509,-0.0591•-0.23205,-0.0586•l•-0.0437,0•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (309 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 165| •••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:'Bitstream•Vera•Sans';-inkscape-font-specification:'Bitstream•Vera•Sans';text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;text-anchor:start;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (606 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 168| •••••••d="m•109,277•c•-4.40886,0•-8,3.59113•-8,8•0,4.40881•3.59114,8•8,8•4.40881,0•8,-3.59119•8,-8•0,-4.40887•-3.59119,-8•-8,-8•z•m•0,1.14286•c•3.79121,0•6.85714,3.06587•6.85714,6.85714•0,3.79121•-3.06593,6.85714•-6.85714,6.85714•-3.79126,0•-6.85714,-3.06593•-6.85714,-6.85714•0,-3.79127•3.06588,-6.85714•6.85714,-6.85714•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (324 > 79)
data/icons/hicolor/scalable/apps/lollypop-symbolic.svg
| 170| •••••••style="color:#bebebe;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:'Andale•Mono';-inkscape-font-specification:Sans;text-indent:0pt;text-align:start;text-decoration:none;text-decoration-line:none;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;display:inline;overflow:visible;visibility:visible;fill:#bebebe;fill-opacity:1;stroke:none;stroke-width:0.99817187;marker:none;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (598 > 79)
data/ArtistView.ui
|  39| ••••••••<signal•name="button-release-event"•handler="_on_label_button_release"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/ArtistView.ui
|  65| ••••••••<signal•name="button-release-event"•handler="_on_image_button_release"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/ArtistView.ui
| 112| ••••••••••••<property•name="tooltip_text"•translatable="yes"•context="artist•context">Add</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/ArtistView.ui
| 127| ••••••••••••<property•name="tooltip_text"•translatable="yes">Similar•artists</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (87 > 79)
data/ArtistView.ui
| 129| ••••••••••••<signal•name="clicked"•handler="_on_lastfm_button_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ArtistView.ui
| 143| ••••••••••••<property•name="tooltip_text"•translatable="yes">Go•to•current•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (91 > 79)
data/ArtistView.ui
| 146| ••••••••••••<signal•name="clicked"•handler="_on_jump_button_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ToolbarTitle.ui
|   8| ••••<signal•name="button-press-event"•handler="_on_title_press_button"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ToolbarTitle.ui
|  47| ••••••••••••<signal•name="button-press-event"•handler="_on_progress_press_button"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (96 > 79)
data/ToolbarTitle.ui
|  48| ••••••••••••<signal•name="button-release-event"•handler="_on_progress_release_button"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/ToolbarTitle.ui
|  49| ••••••••••••<signal•name="scroll-event"•handler="_on_scroll_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/ToolbarTitle.ui
|  50| ••••••••••••<signal•name="value-changed"•handler="_on_value_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ToolbarEnd.ui
|  14| ••••••••••••••<attribute•name="label"•translatable="yes">Shuffle•albums</attribute>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ToolbarEnd.ui
|  19| ••••••••••••••<attribute•name="label"•translatable="yes">Shuffle•tracks</attribute>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ToolbarEnd.ui
|  27| ••••••••••••••<attribute•name="label"•translatable="yes">Continuous•playback</attribute>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/ToolbarEnd.ui
|  32| ••••••••••••••<attribute•name="label"•translatable="yes">Repeat•track</attribute>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/ToolbarEnd.ui
|  37| ••••••••••••••<attribute•name="label"•translatable="yes">Do•not•repeat</attribute>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/ToolbarEnd.ui
|  87| ••••••••••••<property•name="tooltip_text"•translatable="yes">Playback</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/ToolbarEnd.ui
|  89| ••••••••••••<signal•name="toggled"•handler="_on_shuffle_button_toggled"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/ToolbarEnd.ui
| 110| ••••••••••••<signal•name="button-press-event"•handler="_on_party_press_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (92 > 79)
data/ToolbarEnd.ui
| 118| ••••••••••••••••<signal•name="toggled"•handler="_on_party_button_toggled"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (88 > 79)
data/PlaylistEditWidget.ui
|  51| ••••••••••••••••<signal•name="clicked"•handler="_on_delete_confirm"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/PlaylistEditWidget.ui
| 114| ••••••••••••••••<signal•name="changed"•handler="_on_selection_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (85 > 79)
data/ToolbarPlayback.ui
|  10| ••••••••••••<signal•name="clicked"•handler="_on_prev_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/ToolbarPlayback.ui
|  19| ••••••••••••<property•name="tooltip_text"•translatable="yes">Previous</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/ToolbarPlayback.ui
|  24| ••••••••••••••••<property•name="icon_name">media-skip-backward-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/ToolbarPlayback.ui
|  37| ••••••••••••<signal•name="clicked"•handler="_on_play_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/ToolbarPlayback.ui
|  51| ••••••••••••••••<property•name="icon_name">media-playback-pause-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ToolbarPlayback.ui
|  57| ••••••••••••••••<property•name="icon_name">media-playback-start-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/ToolbarPlayback.ui
|  70| ••••••••••••<signal•name="clicked"•handler="_on_next_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/ToolbarPlayback.ui
|  84| ••••••••••••••••<property•name="icon_name">media-skip-forward-symbolic</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/PlaylistsManagerWidget.ui
|  51| ••••••••••••••••<signal•name="clicked"•handler="_on_delete_confirm"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/PlaylistsManagerWidget.ui
| 107| ••••••••••••<signal•name="key-press-event"•handler="_on_keyboard_event"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (86 > 79)
data/PlaylistsManagerWidget.ui
| 108| ••••••••••••<signal•name="row-activated"•handler="_on_row_activated"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/LovedWidget.ui
|  14| ••••••••<signal•name="button-press-event"•handler="_on_button_press"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/LovedWidget.ui
|  15| ••••••••<signal•name="enter-notify-event"•handler="_on_enter_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/LovedWidget.ui
|  16| ••••••••<signal•name="leave-notify-event"•handler="_on_leave_notify"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/PlaylistsManagerView.ui
|  46| ••••••••••••<signal•name="clicked"•handler="_on_back_btn_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/TuneinPopover.ui
|  89| ••••••••<signal•name="search-changed"•handler="_on_search_changed"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/InternalSearchRow.ui
|  66| ••••••••<property•name="tooltip_text"•translatable="yes">Add•to•playlist</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/InternalSearchRow.ui
|  86| ••••••••<property•name="tooltip_text"•translatable="yes">Add•to•queue</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/PlaylistView.ui
|  73| ••••••••••••<signal•name="clicked"•handler="_on_edit_button_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/PlaylistView.ui
|  89| ••••••••••••<signal•name="clicked"•handler="_on_jump_button_clicked"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/PlaylistView.ui
| 101| ••••••••••••<property•name="tooltip_text"•translatable="yes">Unsplit•view</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/PlaylistView.ui
| 104| ••••••••••••<signal•name="toggled"•handler="_on_split_button_toggled"•swapped="no"/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (84 > 79)
data/Shortcuts.ui
|  13| ••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">General</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (98 > 79)
data/Shortcuts.ui
|  17| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Settings</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (103 > 79)
data/Shortcuts.ui
|  24| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Search</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/Shortcuts.ui
|  31| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Party•mode</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (105 > 79)
data/Shortcuts.ui
|  38| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Mini•Player</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (106 > 79)
data/Shortcuts.ui
|  45| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Show•genres</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (106 > 79)
data/Shortcuts.ui
|  52| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Show/Hide•filter</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (111 > 79)
data/Shortcuts.ui
|  59| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Lock•playback</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (108 > 79)
data/Shortcuts.ui
|  66| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Show/Hide•volume•control</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (119 > 79)
data/Shortcuts.ui
|  73| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Fullscreen</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (105 > 79)
data/Shortcuts.ui
|  82| ••••••••••••<property•name="title"���translatable="yes"•context="shortcut•window">Playback</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/Shortcuts.ui
|  86| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Play</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/Shortcuts.ui
|  93| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Pause</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/Shortcuts.ui
| 100| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Stop</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/Shortcuts.ui
| 107| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Next•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (105 > 79)
data/Shortcuts.ui
| 114| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Previous•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (109 > 79)
data/Shortcuts.ui
| 121| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Skip•current•album</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (113 > 79)
data/Shortcuts.ui
| 128| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Love•current•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (113 > 79)
data/Shortcuts.ui
| 135| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Repeat•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (107 > 79)
data/Shortcuts.ui
| 142| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Skip•backward•in•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (117 > 79)
data/Shortcuts.ui
| 149| ••••••••••••••••<property•name="title"•translatable="yes"•context="shortcut•window">Skip•forward•in•track</property>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (116 > 79)
data/icons/hicolor/lollypop.svg
|   3| 
|   4| <svg
|   5| •••xmlns:dc="http://purl.org/dc/elements/1.1/"
|   6| •••xmlns:cc="http://creativecommons.org/ns#"
|   7| •••xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
|   8| •••xmlns:svg="http://www.w3.org/2000/svg"
|   9| •••xmlns="http://www.w3.org/2000/svg"
|  10| •••xmlns:xlink="http://www.w3.org/1999/xlink"
|  11| •••xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"
|  12| •••xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"
|  13| •••inkscape:export-ydpi="90.000000"
|  14| •••inkscape:export-xdpi="90.000000"
|  15| •••inkscape:export-filename="/home/lapo/firewall.png"
|  16| •••width="400"
|  17| •••height="300"
|  18| •••id="svg11300"
|  19| •••sodipodi:version="0.32"
|  20| •••inkscape:version="0.91+devel+osxmenu•r12898"
|  21| •••sodipodi:docname="Lollypop_player.svg"
|  22| •••inkscape:output_extension="org.inkscape.output.svg.inkscape"
|  23| •••version="1.0"
|  24| •••style="display:inline;enable-background:new">
|  25| ••<title
|  26| •••••id="title4872">Firewall</title>
|  27| ••<sodipodi:namedview
|  28| •••••stroke="#ef2929"
|  29| •••••fill="#f57900"
|  30| •••••id="base"
|  31| •••••pagecolor="#474747"
|  32| •••••bordercolor="#666666"
|  33| •••••borderopacity="0.25490196"
|  34| •••••inkscape:pageopacity="0"
|  35| •••••inkscape:pageshadow="2"
|  36| •••••inkscape:zoom="1.4142136"
|  37| •••••inkscape:cx="66.111241"
|  38| •••••inkscape:cy="93.922842"
|  39| •••••inkscape:current-layer="layer2"
|  40| •••••showgrid="false"
|  41| •••••inkscape:grid-bbox="true"
|  42| •••••inkscape:document-units="px"
|  43| •••••inkscape:showpageshadow="false"
|  44| •••••inkscape:window-width="1280"
|  45| •••••inkscape:window-height="751"
|  46| •••••inkscape:window-x="0"
|  47| •••••inkscape:window-y="23"
|  48| •••••width="400px"
|  49| •••••height="300px"
|  50| •••••inkscape:snap-nodes="false"
|  51| •••••inkscape:snap-bbox="true"
|  52| •••••gridtolerance="10000"
|  53| •••••inkscape:object-nodes="true"
|  54| •••••inkscape:snap-grids="true"
|  55| •••••showguides="false"
|  56| •••••inkscape:guide-bbox="true"
|  57| •••••inkscape:window-maximized="0"
|  58| •••••inkscape:snap-center="true"
|  59| •••••inkscape:snap-object-midpoints="true"
|  60| •••••inkscape:snap-page="true"
|  61| •••••inkscape:snap-bbox-midpoints="true">
|  62| ••••<inkscape:grid
|  63| •••••••spacingy="1px"
|  64| •••••••spacingx="1px"
|  65| •••••••id="grid5883"
|  66| •••••••type="xygrid"
|  67| •••••••enabled="true"
|  68| •••••••visible="true"
|  69| •••••••empspacing="4"
|  70| •••••••snapvisiblegridlinesonly="true"•/>
|  71| ••••<inkscape:grid
|  72| •••••••type="xygrid"
|  73| •••••••id="grid11592"
|  74| •••••••empspacing="2"
|  75| •••••••visible="true"
|  76| •••••••enabled="false"
|  77| •••••••spacingx="0.5px"
|  78| •••••••spacingy="0.5px"
|  79| •••••••color="#ff0000"
|  80| •••••••opacity="0.1254902"
|  81| •••••••empcolor="#ff0000"
|  82| •••••••empopacity="0.25098039"
|  83| •••••••snapvisiblegridlinesonly="true"•/>
|  84| ••••<sodipodi:guide
|  85| •••••••orientation="-0.70710678,0.70710678"
|  86| •••••••position="309.8125,173.625"
|  87| •••••••id="guide9630"•/>
|  88| ••</sodipodi:namedview>
|  89| ••<defs
|  90| •••••id="defs3">
|  91| ••••<linearGradient
|  92| •••••••id="linearGradient6767"
|  93| •••••••inkscape:collect="always">
|  94| ••••••<stop
|  95| •••••••••id="stop6769"
|  96| •••••••••offset="0"
|  97| •••••••••style="stop-color:#ffffff;stop-opacity:1;"•/>
|  98| ••••••<stop
|  99| •••••••••style="stop-color:#ffffff;stop-opacity:0.10980392"
| 100| •••••••••offset="0.320081"
| 101| •••••••••id="stop6773"•/>
| 102| ••••••<stop
| 103| •••••••••id="stop6771"
| 104| •••••••••offset="1"
| 105| •••••••••style="stop-color:#ffffff;stop-opacity:1"•/>
| 106| ••••</linearGradient>
| 107| ••••<linearGradient
| 108| •••••••inkscape:collect="always"
| 109| •••••••id="linearGradient6757">
| 110| ••••••<stop
| 111| •••••••••style="stop-color:#ffffff;stop-opacity:1"
| 112| •••••••••offset="0"
| 113| •••••••••id="stop6759"•/>
| 114| ••••••<stop
| 115| •••••••••style="stop-color:#ffffff;stop-opacity:0"
| 116| •••••••••offset="1"
| 117| •••••••••id="stop6761"•/>
| 118| ••••</linearGradient>
| 119| ••••<linearGradient
| 120| •••••••id="linearGradient5185"
| 121| •••••••inkscape:collect="always">
| 122| ••••••<stop
| 123| •••••••••id="stop5187"
| 124| •••••••••offset="0"
| 125| •••••••••style="stop-color:#000000;stop-opacity:1"•/>
| 126| ••••••<stop
| 127| •••••••••id="stop5189"
| 128| •••••••••offset="1"
| 129| •••••••••style="stop-color:#000000;stop-opacity:0"•/>
| 130| ••••</linearGradient>
| 131| ••••<linearGradient
| 132| •••••••inkscape:collect="always"
| 133| •••••••id="linearGradient4536">
| 134| ••••••<stop
| 135| •••••••••style="stop-color:#ffffff;stop-opacity:1;"
| 136| •••••••••offset="0"
| 137| •••••••••id="stop4538"•/>
| 138| ••••••<stop
| 139| •••••••••style="stop-color:#ffffff;stop-opacity:0;"
| 140| •••••••••offset="1"
| 141| •••••••••id="stop4540"•/>
| 142| ••••</linearGradient>
| 143| ••••<linearGradient
| 144| •••••••inkscape:collect="always"
| 145| •••••••id="linearGradient4522">
| 146| ••••••<stop
| 147| •••••••••style="stop-color:#ff8d7b;stop-opacity:1"
| 148| •••••••••offset="0"
| 149| •••••••••id="stop4524"•/>
| 150| ••••••<stop
| 151| •••••••••style="stop-color:#c9004a;stop-opacity:1"
| 152| •••••••••offset="1"
| 153| •••••••••id="stop4526"•/>
| 154| ••••</linearGradient>
| 155| ••••<radialGradient
| 156| •••••••inkscape:collect="always"
| 157| •••••••xlink:href="#linearGradient5906"
| 158| •••••••id="radialGradient5912"
| 159| •••••••cx="125.6516"
| 160| •••••••cy="1053.6141"
| 161| •••••••fx="125.6516"
| 162| •••••••fy="1053.6141"
| 163| •••••••r="127.77745"
| 164| •••••••gradientUnits="userSpaceOnUse"
| 165| •••••••gradientTransform="matrix(0.73504867,-0.01300132,0.00259775,0.35804546,32.195813,671.24168)"•/>
| 166| ••••<linearGradient
| 167| •••••••inkscape:collect="always"
| 168| •••••••id="linearGradient5906">
| 169| ••••••<stop
| 170| •••••••••style="stop-color:#000000;stop-opacity:1;"
| 171| •••••••••offset="0"
| 172| •••••••••id="stop5908"•/>
| 173| ••••••<stop
| 174| •••••••••style="stop-color:#f50183;stop-opacity:0"
| 175| •••••••••offset="1"
| 176| •••••••••id="stop5910"•/>
| 177| ••••</linearGradient>
| 178| ••••<filter
| 179| •••••••inkscape:collect="always"
| 180| •••••••style="color-interpolation-filters:sRGB"
| 181| •••••••id="filter6207"
| 182| •••••••x="-0.071777351"
| 183| •••••••width="1.1435547"
| 184| •••••••y="-0.071777351"
| 185| •••••••height="1.1435547">
| 186| ••••••<feGaussianBlur
| 187| •••••••••inkscape:collect="always"
| 188| •••••••••stdDeviation="7.1456053"
| 189| •••••••••id="feGaussianBlur6209"•/>
| 190| ••••</filter>
| 191| ••••<filter
| 192| •••••••inkscape:collect="always"
| 193| •••••••style="color-interpolation-filters:sRGB"
| 194| •••••••id="filter5012"
| 195| •••••••x="-0.091443039"
| 196| •••••••width="1.1828861"
| 197| •••••••y="-1.0319999"
| 198| •••••••height="3.0639999">
| 199| ••••••<feGaussianBlur
| 200| •••••••••inkscape:collect="always"
| 201| •••••••••stdDeviation="2.1283914"
| 202| •••••••••id="feGaussianBlur5014"•/>
| 203| ••••</filter>
| 204| ••••<radialGradient
| 205| •••••••inkscape:collect="always"
| 206| •••••••xlink:href="#linearGradient5432"
| 207| •••••••id="radialGradient5136"
| 208| •••••••cx="80.386749"
| 209| •••••••cy="852.18683"
| 210| •••••••fx="80.386749"
| 211| •••••••fy="852.18683"
| 212| •••••••r="109.64706"
| 213| •••••••gradientUnits="userSpaceOnUse"
| 214| •••••••gradientTransform="matrix(0.76001888,0.76001888,-0.90000762,0.90000762,785.13388,23.083241)"•/>
| 215| ••••<linearGradient
| 216| •••••••id="linearGradient5432"
| 217| •••••••inkscape:collect="always">
| 218| ••••••<stop
| 219| •••••••••id="stop5434"
| 220| •••••••••offset="0"
| 221| •••••••••style="stop-color:#ffbcac;stop-opacity:1"•/>
| 222| ••••••<stop
| 223| •••••••••id="stop5436"
| 224| •••••••••offset="1"
| 225| •••••••••style="stop-color:#ff3677;stop-opacity:1"•/>
| 226| ••••</linearGradient>
| 227| ••••<radialGradient
| 228| •••••••inkscape:collect="always"
| 229| •••••••xlink:href="#linearGradient4814"
| 230| •••••••id="radialGradient5450"
| 231| •••••••cx="64.786438"
| 232| •••••••cy="868.7785"
| 233| •••••••fx="64.786438"
| 234| •••••••fy="868.7785"
| 235| •••••••r="60.941174"
| 236| •••••••gradientUnits="userSpaceOnUse"
| 237| •••••••gradientTransform="matrix(1.1525388,0.66541854,-0.80501768,1.3943316,699.13037,-411.99831)"•/>
| 238| ••••<linearGradient
| 239| •••••••inkscape:collect="always"
| 240| •••••••id="linearGradient4814">
| 241| ••••••<stop
| 242| •••••••••style="stop-color:#ffffff;stop-opacity:1"
| 243| •••••••••offset="0"
| 244| •••••••••id="stop4816"•/>
| 245| ••••••<stop
| 246| •••••••••style="stop-color:#fffbf1;stop-opacity:1"
| 247| •••••••••offset="1"
| 248| •••••••••id="stop4818"•/>
| 249| ••••</linearGradient>
| 250| ••••<linearGradient
| 251| •••••••inkscape:collect="always"
| 252| •••••••xlink:href="#linearGradient5436"
| 253| •••••••id="linearGradient5442"
| 254| •••••••x1="128"
| 255| •••••••y1="1031.1857"
| 256| •••••••x2="127.05883"
| 257| •••••••y2="815.65631"
| 258| •••••••gradientUnits="userSpaceOnUse"•/>
| 259| ••••<linearGradient
| 260| •••••••inkscape:collect="always"
| 261| •••••••id="linearGradient5436">
| 262| ••••••<stop
| 263| •••••••••style="stop-color:#c50047;stop-opacity:0.57823128"
| 264| •••••••••offset="0"
| 265| •••••••••id="stop5438"•/>
| 266| ••••••<stop
| 267| •••••••••style="stop-color:#ffc1d7;stop-opacity:0.71372551"
| 268| •••••••••offset="1"
| 269| •••••••••id="stop5440"•/>
| 270| ••••</linearGradient>
| 271| ••••<clipPath
| 272| •••••••clipPathUnits="userSpaceOnUse"
| 273| •••••••id="clipPath5154">
| 274| ••••••<circle
| 275| •••••••••r="109.64706"
| 276| •••••••••cy="924.36218"
| 277| •••••••••cx="128"
| 278| •••••••••id="circle5156"
| 279| •••••••••style="opacity:1;fill:url(#radialGradient5158);fill-opacity:1;stroke:none;stroke-opacity:1"•/>
| 280| ••••</clipPath>
| 281| ••••<filter
| 282| •••••••inkscape:collect="always"
| 283| •••••••style="color-interpolation-filters:sRGB"
| 284| •••••••id="filter5432"
| 285| •••••••x="-0.0792"
| 286| •••••••width="1.1584001"
| 287| •••••••y="-0.0792"
| 288| •••••••height="1.1584001">
| 289| ••••••<feGaussianBlur
| 290| •••••••••inkscape:collect="always"
| 291| •••••••••stdDeviation="7.2367057"
| 292| •••••••••id="feGaussianBlur5434"•/>
| 293| ••••</filter>
| 294| ••••<radialGradient
| 295| •••••••inkscape:collect="always"
| 296| •••••••xlink:href="#linearGradient6001"
| 297| •••••••id="radialGradient6007"
| 298| •••••••cx="102.27371"
| 299| •••••••cy="827.03925"
| 300| •••••••fx="102.27371"
| 301| •••••••fy="827.03925"
| 302| •••••••r="93.226768"
| 303| •••••••gradientTransform="matrix(1.4543001,0,0,0.7948134,-58.791779,197.2402)"
| 304| •••••••gradientUnits="userSpaceOnUse"•/>
| 305| ••••<linearGradient
| 306| •••••••inkscape:collect="always"
| 307| •••••••id="linearGradient6001">
| 308| ••••••<stop
| 309| •••••••••style="stop-color:#ffffff;stop-opacity:1;"
| 310| •••••••••offset="0"
| 311| •••••••••id="stop6003"•/>
| 312| ••••••<stop
| 313| ••���••••••style="stop-color:#ffffff;stop-opacity:0;"
| 314| •••••••••offset="1"
| 315| •••••••••id="stop6005"•/>
| 316| ••••</linearGradient>
| 317| ••••<filter
| 318| •••••••inkscape:collect="always"
| 319| •••••••style="color-interpolation-filters:sRGB"
| 320| •••••••id="filter5759"
| 321| •••••••x="-0.0513"
| 322| •••••••width="1.1026"
| 323| •••••••y="-0.1026"
| 324| •••••••height="1.2052">
| 325| ••••••<feGaussianBlur
| 326| •••••••••inkscape:collect="always"
| 327| •••••••••stdDeviation="3.6145877"
| 328| •••••••••id="feGaussianBlur5761"•/>
| 329| ••••</filter>
| 330| ••••<linearGradient
| 331| •••••••inkscape:collect="always"
| 332| •••••••xlink:href="#linearGradient6001"
| 333| •••••••id="linearGradient6198"
| 334| •••••••x1="125.88235"
| 335| •••••••y1="910.90009"
| 336| •••••••x2="125.88235"
| 337| •••••••y2="956.55133"
| 338| •••••••gradientUnits="userSpaceOnUse"
| 339| •••••••gradientTransform="matrix(1.0302364,0,0,1.0299408,-3.4803214,-28.583242)"•/>
| 340| ••••<radialGradient
| 341| •••••••inkscape:collect="always"
| 342| •••••••xlink:href="#linearGradient6177"
| 343| •••••••id="radialGradient6208"
| 344| •••••••cx="113.59127"
| 345| •••••���•cy="905.62823"
| 346| •••••••fx="113.59127"
| 347| •••••••fy="905.62823"
| 348| •••••••r="32.762299"
| 349| •••••••gradientTransform="matrix(1.5735434,0,0,1.7216413,-66.581494,-661.84942)"
| 350| •••••••gradientUnits="userSpaceOnUse"•/>
| 351| ••••<linearGradient
| 352| •••••••id="linearGradient6177"
| 353| •••••••inkscape:collect="always">
| 354| ••••••<stop
| 355| •••••••••id="stop6179"
| 356| •••••••••offset="0"
| 357| •••••••••style="stop-color:#ffcbb6;stop-opacity:1"•/>
| 358| ••••••<stop
| 359| •••••••••id="stop6181"
| 360| •••••••••offset="1"
| 361| •••••••••style="stop-color:#ff2b79;stop-opacity:1"•/>
| 362| ••••</linearGradient>
| 363| ••••<linearGradient
| 364| •••••••inkscape:collect="always"
| 365| •••••••xlink:href="#linearGradient6058"
| 366| •••••••id="linearGradient6064"
| 367| •••••••x1="137.75073"
| 368| •••••••y1="818.62317"
| 369| •••••••x2="137.75073"
| 370| •••••••y2="1030.603"
| 371| •••••••gradientUnits="userSpaceOnUse"•/>
| 372| ••••<linearGradient
| 373| •••••••inkscape:collect="always"
| 374| •••••••id="linearGradient6058">
| 375| ••••••<stop
| 376| •••••••••id="stop6062"
| 377| •••••••••offset="0"
| 378| ••���••••••style="stop-color:#ffffff;stop-opacity:1"•/>
| 379| ••••••<stop
| 380| •••••••••id="stop6060"
| 381| •••••••••offset="1"
| 382| •••••••••style="stop-color:#0a0a0a;stop-opacity:0.85714287"•/>
| 383| ••••</linearGradient>
| 384| ••••<clipPath
| 385| •••••••clipPathUnits="userSpaceOnUse"
| 386| •••••••id="clipPath5355">
| 387| ••••••<circle
| 388| •••••••••r="109.64706"
| 389| •••••••••cy="924.36218"
| 390| •••••••••cx="128"
| 391| •••••••••id="circle5357"
| 392| •••••••••style="opacity:1;fill:url(#radialGradient5158);fill-opacity:1;stroke:none;stroke-opacity:1"•/>
| 393| ••••</clipPath>
| 394| ••••<filter
| 395| •••••••inkscape:collect="always"
| 396| •••••••style="color-interpolation-filters:sRGB"
| 397| •••••••id="filter6054"
| 398| •••••••x="-0.025776824"
| 399| •••••••width="1.0515536"
| 400| •••••••y="-0.027054055"
| 401| •••••••height="1.0541081">
| 402| ••••••<feGaussianBlur
| 403| •••••••••inkscape:collect="always"
| 404| •••••••••stdDeviation="2.3552941"
| 405| •••••••••id="feGaussianBlur6056"•/>
| 406| ••••</filter>
| 407| ••••<linearGradient
| 408| •••••••inkscape:collect="always"
| 409| •••••••xlink:href="#linearGradient6001"
| 410| •••••••id="linearGradient4812"
| 411| •••••••x1="111.67825"
| 412| •••••••y1="123.82807"
| 413| •••••••x2="133.09865"
| 414| •••••••y2="129.8658"
| 415| •••••••gradientUnits="userSpaceOnUse"
| 416| •••••••gradientTransform="matrix(0.9753759,0,0,0.9753759,3.9025941,798.70919)"•/>
| 417| ••••<filter
| 418| •••••••inkscape:collect="always"
| 419| •••••••style="color-interpolation-filters:sRGB"
| 420| •••••••id="filter4983"
| 421| •••••••x="-0.057641484"
| 422| •••••••width="1.115283"
| 423| •••••••y="-0.050791278"
| 424| •••••••height="1.1015826">
| 425| ••••••<feGaussianBlur
| 426| •••••••••inkscape:collect="always"
| 427| •••••••••stdDeviation="1.1196391"
| 428| •••••••••id="feGaussianBlur4985"•/>
| 429| ••••</filter>
| 430| ••••<clipPath
| 431| •••••••clipPathUnits="userSpaceOnUse"
| 432| •••••••id="clipPath4688">
| 433| ••••••<path
| 434| •••••••••sodipodi:nodetypes="ccccccccccc"
| 435| •••••••••inkscape:connector-curvature="0"
| 436| •••••••••id="path4690"
| 437| •••••••••d="m•106.42383,889.60156•c•-2.2448,-0.0524•-4.09304,1.75264•-4.09375,3.99805•l•0,32.64453•0,32.64453•c•-4e-5,3.07923•3.33305,5.004•6,3.46485•l•28.26953,-16.32227•28.27148,-16.32227•c•2.66559,-1.54001•2.66559,-5.38772•0,-6.92773•l•-28.27148,-16.32227•-28.26953,-16.32226•c•-0.58054,-0.3353•-1.23603,-0.51932•-1.90625,-0.53516•z"
| 438| •••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient4692);fill-opacity:1;fill-rule:nonzero;stroke:#a7003f;stroke-width:1;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"•/>
| 439| ••••</clipPath>
| 440| ••••<filter
| 441| •••••••inkscape:collect="always"
| 442| •••••••style="color-interpolation-filters:sRGB"
| 443| •••••••id="filter4786"
| 444| •••••••x="-0.052536823"
| 445| •••••••width="1.1050736"
| 446| •••••••y="-0.046261732"
| 447| •••••••height="1.0925235">
| 448| ••••••<feGaussianBlur
| 449| •••••••••inkscape:collect="always"
| 450| •••••••••stdDeviation="1.4128072"
| 451| •••���•••••id="feGaussianBlur4788"•/>
| 452| ••••</filter>
| 453| ••••<linearGradient
| 454| •••••••inkscape:collect="always"
| 455| •••••••xlink:href="#linearGradient4690"
| 456| •••••••id="linearGradient4696"
| 457| •••••••x1="132.13025"
| 458| •••••••y1="811.94482"
| 459| •••••••x2="132.13025"
| 460| •••••••y2="1034.0607"
| 461| •••••••gradientUnits="userSpaceOnUse"•/>
| 462| ••••<linearGradient
| 463| •••••••inkscape:collect="always"
| 464| •••••••id="linearGradient4690">
| 465| ••••••<stop
| 466| •••••••••style="stop-color:#ffffff;stop-opacity:0"
| 467| •••••••••offset="0"
| 468| •••••••••id="stop4692"•/>
| 469| ••••••<stop
| 470| •••••••••id="stop4698"
| 471| •••••••••offset="0.49187705"
| 472| •••••••••style="stop-color:#ffffff;stop-opacity:1"•/>
| 473| ••••••<stop
| 474| •••••••••style="stop-color:#ffffff;stop-opacity:0;"
| 475| •••••••••offset="1"
| 476| •••••••••id="stop4694"•/>
| 477| ••••</linearGradient>
| 478| ••••<clipPath
| 479| •••••••clipPathUnits="userSpaceOnUse"
| 480| •••••••id="clipPath4564">
| 481| ••••••<circle
| 482| •••••••••style="opacity:1;fill:url(#radialGradient4568);fill-opacity:1;stroke:none;stroke-opacity:1"
| 483| •••••••••id="circle4566"
| 484| •••••••••cx="128"
| 485| •••••••••cy="924.36218"
| 486| •••••••••r="109.64706"•/>
| 487| ••••</clipPath>
| 488| ••••<filter
| 489| •••••••inkscape:collect="always"
| 490| •••••••style="color-interpolation-filters:sRGB"
| 491| •••••••id="filter4686"
| 492| •••••••x="-0.0252"
| 493| •••••••width="1.0504"
| 494| •••••••y="-0.0252"
| 495| •••••••height="1.0504">
| 496| ••••••<feGaussianBlur
| 497| •••••••••inkscape:collect="always"
| 498| •••••••••stdDeviation="2.2833139"
| 499| •••••••••id="feGaussianBlur4688"•/>
| 500| ••••</filter>
| 501| ••••<filter
| 502| •••••••inkscape:collect="always"
| 503| •••••••style="color-interpolation-filters:sRGB"
| 504| •••••••id="filter4647"
| 505| •••••••x="-0.12099023"
| 506| •••••••width="1.2419806"
| 507| •••••••y="-0.14815068"
| 508| •••••••height="1.2963014">
| 509| ••••••<feGaussianBlur
| 510| •••••••••inkscape:collect="always"
| 511| •••••••••stdDeviation="2.2808577"
| 512| •••••••••id="feGaussianBlur4649"•/>
| 513| ••••</filter>
| 514| ••••<filter
| 515| •••••••inkscape:collect="always"
| 516| •••••••style="color-interpolation-filters:sRGB"
| 517| •���•••••id="filter5375"
| 518| •••••••x="-0.0348"
| 519| •••••••width="1.0696"
| 520| •••••••y="-0.0348"
| 521| •••••••height="1.0696">
| 522| ••••••<feGaussianBlur
| 523| •••••••••inkscape:collect="always"
| 524| •••••••••stdDeviation="2.6705035"
| 525| •••••••••id="feGaussianBlur5377"•/>
| 526| ••••</filter>
| 527| ••••<linearGradient
| 528| •••••••inkscape:collect="always"
| 529| •••••••xlink:href="#linearGradient6001"
| 530| •••••••id="linearGradient5494"
| 531| •••••••x1="130.81476"
| 532| •••••••y1="797.09662"
| 533| •••••••x2="130.81476"
| 534| •••••••y2="869.2215"
| 535| •••••••gradientUnits="userSpaceOnUse"
| 536| •••••••gradientTransform="matrix(0.89532561,0,0,0.89532561,13.39832,96.702213)"•/>
| 537| ••••<linearGradient
| 538| •••••••inkscape:collect="always"
| 539| •••••••xlink:href="#linearGradient5532"
| 540| •••••••id="linearGradient5538"
| 541| •••••••x1="89.853088"
| 542| •••••••y1="838.67029"
| 543| •••••••x2="89.853088"
| 544| •••••••y2="1064.4746"
| 545| •••••••gradientUnits="userSpaceOnUse"•/>
| 546| ••••<linearGradient
| 547| •••••••inkscape:collect="always"
| 548| •••••••id="linearGradient5532">
| 549| ••••••<stop
| 550| •••���•••••style="stop-color:#ffffff;stop-opacity:0.44897959"
| 551| •••••••••offset="0"
| 552| •••••••••id="stop5534"•/>
| 553| ••••••<stop
| 554| •••••••••style="stop-color:#e20053;stop-opacity:0.27210885"
| 555| •••••••••offset="1"
| 556| •••••••••id="stop5536"•/>
| 557| ••••</linearGradient>
| 558| ••••<filter
| 559| •••••••inkscape:collect="always"
| 560| •••••••style="color-interpolation-filters:sRGB"
| 561| •••••••id="filter5676"
| 562| •••••••x="-0.0144"
| 563| •••••••width="1.0288"
| 564| •••••••y="-0.0144"
| 565| •••••••height="1.0288">
| 566| ••••••<feGaussianBlur
| 567| •••••••••inkscape:collect="always"
| 568| •••••••••stdDeviation="1.3375778"
| 569| •••••••••id="feGaussianBlur5678"•/>
| 570| ••••</filter>
| 571| ••••<linearGradient
| 572| •••••••inkscape:collect="always"
| 573| •••••••xlink:href="#linearGradient6001"
| 574| •••••••id="linearGradient5682"
| 575| •••••••gradientUnits="userSpaceOnUse"
| 576| •••••••gradientTransform="matrix(0.89571902,0,0,0.89569187,-978.82687,-1178.5871)"
| 577| •••••••x1="130.81476"
| 578| •••••••y1="797.09662"
| 579| •••••••x2="130.81476"
| 580| •••••••y2="869.2215"•/>
| 581| ••••<radialGradient
| 582| ••���••••inkscape:collect="always"
| 583| •••••••xlink:href="#linearGradient6001"
| 584| •••••••id="radialGradient6175"
| 585| •••••••cx="121.00076"
| 586| •••••••cy="893.57086"
| 587| •••••••fx="121.00076"
| 588| •••••••fy="893.57086"
| 589| •••••••r="23.090113"
| 590| •••••••gradientTransform="matrix(-0.99728124,1.3274369,-0.93371492,-0.70108225,1076.8672,1369.0319)"
| 591| •••••••gradientUnits="userSpaceOnUse"•/>
| 592| ••••<clipPath
| 593| •••••••clipPathUnits="userSpaceOnUse"
| 594| •••••••id="clipPath6215">
| 595| ••••••<path
| 596| •••••••••sodipodi:nodetypes="ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
| 597| •••••••••id="path6217"
| 598| •••••••••d="m•105.17325,806.18572•c•-3.06859,0.56361•-6.11393,1.24721•-9.129005,2.04923•-3.838255,1.06506•-7.62084,2.32142•-11.333578,3.76438•-3.712189,1.44307•-7.34989,3.07087•-10.899472,4.87732•-3.549153,1.80656•-7.005749,3.78947•-10.35684,5.94129•-3.351877,2.15253•-6.593991,4.47137•-9.714191,6.94783•-3.119992,2.47544•-6.114241,5.10535•-8.971529,7.87988•-0.367219,0.38909•-0.731819,0.78065•-1.093777,1.17464•2.60205,17.85956•16.832359,40.03752•30.863064,55.74236•-4.76734,8.84435•-7.265993,18.73329•-7.272057,28.78068•0.02104,2.87431•0.246096,5.7435•0.673482,8.58593•-20.257302,-9.18513•-43.077023,-26.53494•-52.798465,-47.36396•-0.440667,1.15171•-0.863474,2.31018•-1.268271,3.47498•-1.176789,3.80495•-2.162562,7.66637•-2.953625,11.56979•-0.79154,3.90311•-1.3874065,7.84335•-1.7853678,11.80598•-0.39733,3.96334•-0.5961891,7.94407•-0.5958321,11.92728•-4.394e-4,2.81936•0.098928,5.63785•0.2979155,8.45018•0.282275,3.97319•0.763088,7.92978•1.4406374,11.85493•0.625626,3.51826•1.408798,7.00668•2.347153,10.45473•16.778133,6.68355•43.114514,5.45001•63.748015,1.14301•6.818545,11.02763•16.987182,19.58379•29.018153,24.41667•-18.071844,12.93645•-44.490188,24.02095•-67.37308,22.03245•1.384097,1.665•2.813203,3.2921•4.285735,4.8794•2.774977,2.8571•5.691103,5.5737•8.737453,8.1395•3.046107,2.5658•6.218619,4.9777•9.505651,7.2266•3.287242,2.2488•6.684891,4.3319•10.180217,6.2413•3.495379,1.9096•7.084075,3.6433•10.752641,5.1944•3.66896,1.5509•7.413193,2.9174•11.218668,4.0942•1.438565,0.3959•2.884421,0.7648•4.336807,1.1066•14.138748,-11.1844•26.206378,-34.5828•32.780368,-54.56406•12.95816,-0.38251•25.45395,-4.90132•35.65955,-12.89544•2.15922,22.12638•-1.46693,50.5581•-14.64692,69.3832•3.06859,-0.5636•6.11393,-1.2473•9.129,-2.0493•3.83826,-1.0651•7.62084,-2.3214•11.33358,-3.7644•3.71219,-1.4431•7.34989,-3.0709•10.89947,-4.8773•3.54915,-1.8066•7.00575,-3.7895•10.35684,-5.9413•3.35188,-2.1525•6.59399,-4.4714•9.71419,-6.9478•3.11999,-2.4754•6.11424,-5.1054•8.97153,-7.8799•0.36722,-0.3891•0.73182,-0.7806•1.09378,-1.1746•-2.60204,-17.85957•-16.83236,-40.03755•-30.86307,-55.74238•4.76735,-8.84435•7.266,-18.7333•7.27207,-28.78069•-0.021,-2.8743•-0.24611,-5.74349•-0.6735,-8.58592•20.25731,9.18513•43.07704,26.53494•52.79848,47.36396•0.44067,-1.15171•0.86347,-2.31018•1.26827,-3.47499•1.17679,-3.80495•2.16256,-7.66636•2.95362,-11.56978•0.79154,-3.90311•1.38741,-7.84335•1.78537,-11.80598•0.39733,-3.96334•0.59619,-7.94408•0.59583,-11.92729•4.4e-4,-2.81936•-0.0989,-5.63784•-0.29791,-8.45017•-0.28228,-3.97319•-0.76309,-7.92978•-1.44064,-11.85493•-0.62776,-3.53416•-1.41449,-7.03823•-2.35779,-10.50154•-20.56165,-7.32804•-45.89823,-4.79548•-63.74906,-1.11372•-6.81835,-11.01918•-16.98234,-19.56874•-29.00647,-24.39915•18.07184,-12.93645•44.49019,-24.02091•67.37307,-22.03241•-1.38409,-1.66502•-2.8132,-3.2921•-4.28573,-4.87944•-2.77498,-2.85712•-5.6911,-5.57368•-8.73745,-8.13949•-3.04611,-2.56581•-6.21862,-4.97769•-9.50565,-7.22659•-3.28724,-2.24885•-6.68489,-4.3319•-10.18022,-6.24135•-3.49538,-1.90963•-7.08407,-3.64325•-10.75264,-5.19438•-3.66896,-1.55092•-7.41319,-2.91736•-11.21867,-4.09421•-1.42662,-0.39262•-2.86041,-0.75869•-4.30063,-1.09804•-14.14688,11.18369•-26.2293,34.57475•-32.8107,54.55552•-12.96018,0.38127•-25.4582,4.90015•-35.665394,12.89544•-2.15922,-22.12637•1.466931,-50.55807•14.646924,-69.38315•z"
| 599| •••••••••style="opacity:1;fill:url(#radialGradient6219);fill-opacity:1;stroke:none;stroke-opacity:1"
| 600| •••••••••inkscape:connector-curvature="0"•/>
| 601| ••••</clipPath>
| 602| ••••<filter
| 603| •••••••inkscape:collect="always"
| 604| •••���•••style="color-interpolation-filters:sRGB"
| 605| •••••••id="filter6277"
| 606| •••••••x="-0.034464333"
| 607| •••••••width="1.0689287"
| 608| •••••••y="-0.035142269"
| 609| •••••••height="1.0702845">
| 610| ••••••<feGaussianBlur
| 611| •••••••••inkscape:collect="always"
| 612| •••••••••stdDeviation="3.4309879"
| 613| •••••••••id="feGaussianBlur6279"•/>
| 614| ••••</filter>
| 615| ••••<filter
| 616| •••••••inkscape:collect="always"
| 617| •••••••style="color-interpolation-filters:sRGB"
| 618| •••••••id="filter5051"
| 619| •••••••x="-0.034437899"
| 620| •••••••width="1.0688758"
| 621| •••••••y="-0.12501153"
| 622| •••••••height="1.2500231">
| 623| ••••••<feGaussianBlur
| 624| •••••••••inkscape:collect="always"
| 625| •••••••••stdDeviation="0.35312063"
| 626| •••••••••id="feGaussianBlur5053"•/>
| 627| ••••</filter>
| 628| ••••<radialGradient
| 629| •••••••inkscape:collect="always"
| 630| •••••••xlink:href="#linearGradient6177"
| 631| •••••••id="radialGradient5255"
| 632| •••••••gradientUnits="userSpaceOnUse"
| 633| •••••••gradientTransform="translate(0,-0.0942412)"
| 634| •••••••cx="306.15732"
| 635| •••••••cy="224.96582"
| 636| •••••••fx="306.15732"
| 637| •••••••fy="224.96582"
| 638| •••••••r="7.9568801"•/>
| 639| ••••<linearGradient
| 640| •••••••inkscape:collect="always"
| 641| •••••••xlink:href="#linearGradient4522"
| 642| •••••••id="linearGradient5257"
| 643| •••••••gradientUnits="userSpaceOnUse"
| 644| •••••••gradientTransform="translate(0,-0.0942412)"
| 645| •••••••x1="305.12753"
| 646| •••••••y1="223.89174"
| 647| •••••••x2="315.69815"
| 648| •••••••y2="235.2532"•/>
| 649| ••••<linearGradient
| 650| •••••••inkscape:collect="always"
| 651| •••••••xlink:href="#linearGradient4536"
| 652| •••••••id="linearGradient5259"
| 653| •••••••gradientUnits="userSpaceOnUse"
| 654| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
| 655| •••••••x1="311.17889"
| 656| •••••••y1="222.02882"
| 657| •••••••x2="311.17889"
| 658| •••••••y2="232.05907"•/>
| 659| ••••<radialGradient
| 660| •••••••inkscape:collect="always"
| 661| •••••••xlink:href="#linearGradient4814"
| 662| •••••••id="radialGradient5261"
| 663| •••••••gradientUnits="userSpaceOnUse"
| 664| •••••••gradientTransform="matrix(0.07050551,0.04070639,-0.04924624,0.08529698,345.93839,147.25747)"
| 665| •••••••cx="64.786438"
| 666| •••••••cy="868.7785"
| 667| ••���••••fx="64.786438"
| 668| •••••••fy="868.7785"
| 669| •••••••r="60.941174"•/>
| 670| ••••<radialGradient
| 671| •••••••inkscape:collect="always"
| 672| •••••••xlink:href="#linearGradient6177"
| 673| •••••••id="radialGradient5263"
| 674| •••••••gradientUnits="userSpaceOnUse"
| 675| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
| 676| •••••••cx="113.59127"
| 677| •••••••cy="905.62823"
| 678| •••••••fx="113.59127"
| 679| •••••••fy="905.62823"
| 680| •••••••r="32.762299"•/>
| 681| ••••<linearGradient
| 682| •••••••inkscape:collect="always"
| 683| •••••••xlink:href="#linearGradient5185"
| 684| •••••••id="linearGradient5265"
| 685| •••••••gradientUnits="userSpaceOnUse"
| 686| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
| 687| •••••••x1="311.17889"
| 688| •••••••y1="235.71904"
| 689| •••••••x2="311.17889"
| 690| •••••••y2="226.8945"•/>
| 691| ••••<filter
| 692| •••••••inkscape:collect="always"
| 693| •••••••style="color-interpolation-filters:sRGB"
| 694| •••••••id="filter6749"
| 695| •••••••x="-0.0528"
| 696| •••••••width="1.1056"
| 697| •••••••y="-0.0528"
| 698| •••••••height="1.1056">
| 699| ••••���•<feGaussianBlur
| 700| •••••••••inkscape:collect="always"
| 701| •••••••••stdDeviation="0.30119703"
| 702| •••••••••id="feGaussianBlur6751"•/>
| 703| ••••</filter>
| 704| ••••<linearGradient
| 705| •••••••inkscape:collect="always"
| 706| •••••••xlink:href="#linearGradient6757"
| 707| •••••••id="linearGradient6755"
| 708| •••••••gradientUnits="userSpaceOnUse"
| 709| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
| 710| •••••••x1="311.17889"
| 711| •••••••y1="235.71904"
| 712| •••••••x2="311.17889"
| 713| •••••••y2="226.8945"•/>
| 714| ••••<linearGradient
| 715| •••••••inkscape:collect="always"
| 716| •••••••xlink:href="#linearGradient6767"
| 717| •••••••id="linearGradient6765"
| 718| •••••••gradientUnits="userSpaceOnUse"
| 719| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
| 720| •••••••x1="311.03241"
| 721| •••••••y1="233.34361"
| 722| •••••••x2="312.46051"
| 723| •••••••y2="223.41736"•/>
| 724| ••••<filter
| 725| •••••••inkscape:collect="always"
| 726| •••••••style="color-interpolation-filters:sRGB"
| 727| •••••••id="filter6891"
| 728| •••••••x="-0.0912"
| 729| •••••••width="1.1824"
| 730| •••••••y="-0.0912"
| 731| •••••••height="1.1824">
| 732| ••••••<feGaussianBlur
| 733| •••••••••inkscape:collect="always"
| 734| •••••••••stdDeviation="0.52024941"
| 735| •••••••••id="feGaussianBlur6893"•/>
| 736| ••••</filter>
| 737| ••••<linearGradient
| 738| •••••••inkscape:collect="always"
| 739| •••••••xlink:href="#linearGradient6767"
| 740| •••••••id="linearGradient9898"
| 741| •••••••gradientUnits="userSpaceOnUse"
| 742| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
| 743| •••••••x1="311.03241"
| 744| •••••••y1="233.34361"
| 745| •••••••x2="312.46051"
| 746| •••••••y2="223.41736"•/>
| 747| ••••<filter
| 748| •••••••inkscape:collect="always"
| 749| •••••••style="color-interpolation-filters:sRGB"
| 750| •••••••id="filter10986"
| 751| •••••••x="-0.065801784"
| 752| •••••••width="1.1316036"
| 753| •••••••y="-0.80123349"
| 754| •••••••height="2.602467">
| 755| ••••••<feGaussianBlur
| 756| •••••••••inkscape:collect="always"
| 757| •••••••••stdDeviation="0.70942548"
| 758| •••••••••id="feGaussianBlur10988"•/>
| 759| ••••</filter>
| 760| ••••<filter
| 761| •••••••inkscape:collect="always"
| 762| •••••••style="color-interpolation-filters:sRGB"
| 763| •••••••id="filter10986-3"
| 764| •••••••x="-0.065801784"
| 765| •••••••width="1.1316036"
| 766| •••••••y="-0.80123347"
| 767| •••••••height="2.6024671">
| 768| ••••••<feGaussianBlur
| 769| •••••••••inkscape:collect="always"
| 770| •••••••••stdDeviation="0.70942548"
| 771| •••••••••id="feGaussianBlur10988-8"•/>
| 772| ••••</filter>
| 773| ••••<radialGradient
| 774| •••••••inkscape:collect="always"
| 775| •••••••xlink:href="#linearGradient6177"
| 776| •••••••id="radialGradient5255-8"
| 777| •••••••gradientUnits="userSpaceOnUse"
| 778| •••••••gradientTransform="translate(0,-0.0942412)"
| 779| •••••••cx="306.15732"
| 780| •••••••cy="224.96582"
| 781| •••••••fx="306.15732"
| 782| •••••••fy="224.96582"
| 783| •••••••r="7.9568801"���/>
| 784| ••••<linearGradient
| 785| •••••••inkscape:collect="always"
| 786| •••••••xlink:href="#linearGradient4522"
| 787| •••••••id="linearGradient5257-2"
| 788| •••••••gradientUnits="userSpaceOnUse"
| 789| •••••••gradientTransform="translate(0,-0.0942412)"
| 790| •••••••x1="305.12753"
| 791| •••••••y1="223.89174"
| 792| •••••••x2="315.69815"
| 793| •••••••y2="235.2532"•/>
| 794| ••••<radialGradient
| 795| •••••••inkscape:collect="always"
| 796| •••••••xlink:href="#linearGradient4814"
| 797| •••••••id="radialGradient5261-4"
| 798| •••••••gradientUnits="userSpaceOnUse"
| 799| •••••••gradientTransform="matrix(0.07050551,0.04070639,-0.04924624,0.08529698,345.93839,147.25747)"
| 800| •••••••cx="64.786438"
| 801| •••••••cy="868.7785"
| 802| •••••••fx="64.786438"
| 803| •••••••fy="868.7785"
| 804| •••••••r="60.941174"•/>
| 805| ••••<radialGradient
| 806| •••••••inkscape:collect="always"
| 807| •••••••xlink:href="#linearGradient6177"
| 808| •••••••id="radialGradient5263-5"
| 809| •••••••gradientUnits="userSpaceOnUse"
| 810| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
| 811| •••••••cx="113.59127"
| 812| •••••••cy="905.62823"
| 813| •••••••fx="113.59127"
| 814| •���•••••fy="905.62823"
| 815| •••••••r="32.762299"•/>
| 816| ••••<linearGradient
| 817| •••••••inkscape:collect="always"
| 818| •••••••xlink:href="#linearGradient5185"
| 819| •••••••id="linearGradient5265-6"
| 820| •••••••gradientUnits="userSpaceOnUse"
| 821| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
| 822| •••••••x1="311.17889"
| 823| •••••••y1="235.71904"
| 824| •••••••x2="311.17889"
| 825| •••••••y2="226.8945"•/>
| 826| ••••<filter
| 827| •••••••inkscape:collect="always"
| 828| •••••••style="color-interpolation-filters:sRGB"
| 829| •••••••id="filter6749-6"
| 830| •••••••x="-0.0528"
| 831| •••••••width="1.1056"
| 832| •••••••y="-0.0528"
| 833| •••••••height="1.1056">
| 834| ••••••<feGaussianBlur
| 835| •••••••••inkscape:collect="always"
| 836| •••••••••stdDeviation="0.30119703"
| 837| •••••••••id="feGaussianBlur6751-5"•/>
| 838| ••••</filter>
| 839| ••••<linearGradient
| 840| •••••••inkscape:collect="always"
| 841| •••••••xlink:href="#linearGradient6757"
| 842| •••••••id="linearGradient6755-0"
| 843| •••••••gradientUnits="userSpaceOnUse"
| 844| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
| 845| ••••���••x1="311.17889"
| 846| •••••••y1="235.71904"
| 847| •••••••x2="311.17889"
| 848| •••••••y2="226.8945"•/>
| 849| ••••<filter
| 850| •••••••inkscape:collect="always"
| 851| •••••••style="color-interpolation-filters:sRGB"
| 852| •••••••id="filter6891-2"
| 853| •••••••x="-0.091200002"
| 854| •••••••width="1.1824"
| 855| •••••••y="-0.091200002"
| 856| •••••••height="1.1824">
| 857| ••••••<feGaussianBlur
| 858| •••••••••inkscape:collect="always"
| 859| •••••••••stdDeviation="0.52024941"
| 860| •••••••••id="feGaussianBlur6893-5"•/>
| 861| ••••</filter>
| 862| ••••<linearGradient
| 863| •••••••inkscape:collect="always"
| 864| •••••••xlink:href="#linearGradient6757"
| 865| •••••••id="linearGradient5259-7"
| 866| •••••••gradientUnits="userSpaceOnUse"
| 867| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
| 868| •••••••x1="311.17889"
| 869| •••••••y1="222.02882"
| 870| •••••••x2="311.17889"
| 871| •••••••y2="232.05907"•/>
| 872| ••••<linearGradient
| 873| •••••••inkscape:collect="always"
| 874| •••••••xlink:href="#linearGradient6767"
| 875| •••••••id="linearGradient9898-7"
| 876| •••••••gradientUnits="userSpaceOnUse"
| 877| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
| 878| •••••••x1="311.03241"
| 879| •••••••y1="233.34361"
| 880| •••••••x2="312.46051"
| 881| •••••••y2="223.41736"•/>
| 882| ••••<linearGradient
| 883| •••••••inkscape:collect="always"
| 884| •••••••xlink:href="#linearGradient6767"
| 885| •••••••id="linearGradient6765-3"
| 886| •••••••gradientUnits="userSpaceOnUse"
| 887| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
| 888| •••••••x1="311.03241"
| 889| •••••••y1="233.34361"
| 890| •••••••x2="312.46051"
| 891| •••••••y2="223.41736"•/>
| 892| ••••<filter
| 893| •••••••inkscape:collect="always"
| 894| •••••••style="color-interpolation-filters:sRGB"
| 895| •••••••id="filter10986-3-6"
| 896| •••••••x="-0.065801784"
| 897| •••••••width="1.1316036"
| 898| •••••••y="-0.80123347"
| 899| •••••••height="2.6024671">
| 900| ••••••<feGaussianBlur
| 901| •••••••••inkscape:collect="always"
| 902| •••••••••stdDeviation="0.70942548"
| 903| •••••••••id="feGaussianBlur10988-8-7"•/>
| 904| ••••</filter>
| 905| ••••<radialGradient
| 906| •••••••inkscape:collect="always"
| 907| •••••••xlink:href="#linearGradient6177"
| 908| •••••••id="radialGradient5255-8-1"
| 909| •••••••gradientUnits="userSpaceOnUse"
| 910| •••••••gradientTransform="translate(0,-0.0942412)"
| 911| •••••••cx="306.15732"
| 912| •••••••cy="224.96582"
| 913| •••••••fx="306.15732"
| 914| •••••••fy="224.96582"
| 915| •••••••r="7.9568801"•/>
| 916| ••••<linearGradient
| 917| •••••••inkscape:collect="always"
| 918| •••••••xlink:href="#linearGradient4522"
| 919| •••••••id="linearGradient5257-2-9"
| 920| •••••••gradientUnits="userSpaceOnUse"
| 921| •••••••gradientTransform="translate(0,-0.0942412)"
| 922| •••••••x1="305.12753"
| 923| •••••••y1="223.89174"
| 924| •••••••x2="315.69815"
| 925| •••••••y2="235.2532"•/>
| 926| ••••<radialGradient
| 927| •••••••inkscape:collect="always"
| 928| •••••••xlink:href="#linearGradient4814"
| 929| •••••••id="radialGradient5261-4-1"
| 930| •••••••gradientUnits="userSpaceOnUse"
| 931| •••••••gradientTransform="matrix(0.07050551,0.04070639,-0.04924624,0.08529698,345.93839,147.25747)"
| 932| •••••••cx="64.786438"
| 933| •••••••cy="868.7785"
| 934| •••••••fx="64.786438"
| 935| •••••••fy="868.7785"
| 936| •••••••r="60.941174"•/>
| 937| ••••<radialGradient
| 938| •••••••inkscape:collect="always"
| 939| •••••••xlink:href="#linearGradient6177"
| 940| •••••••id="radialGradient5263-5-0"
| 941| •••••••gradientUnits="userSpaceOnUse"
| 942| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
| 943| •••••••cx="113.59127"
| 944| •••••••cy="905.62823"
| 945| •••••••fx="113.59127"
| 946| •••••••fy="905.62823"
| 947| •••••••r="32.762299"•/>
| 948| ••••<linearGradient
| 949| •••••••inkscape:collect="always"
| 950| •••••••xlink:href="#linearGradient5185"
| 951| •••••••id="linearGradient5265-6-9"
| 952| •••••••gradientUnits="userSpaceOnUse"
| 953| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
| 954| •••••••x1="311.17889"
| 955| •••••••y1="235.71904"
| 956| •••••••x2="311.17889"
| 957| •••••••y2="226.8945"•/>
| 958| ••••<filter
| 959| •••••••inkscape:collect="always"
| 960| •••••••style="color-interpolation-filters:sRGB"
| 961| •••••••id="filter6749-6-9"
| 962| •••••••x="-0.0528"
| 963| •••••••width="1.1056"
| 964| •••••••y="-0.0528"
| 965| •••••••height="1.1056">
| 966| ••••••<feGaussianBlur
| 967| •••••••••inkscape:collect="always"
| 968| •••••••••stdDeviation="0.30119703"
| 969| •••••••••id="feGaussianBlur6751-5-7"•/>
| 970| ••••</filter>
| 971| ••���•<linearGradient
| 972| •••••••inkscape:collect="always"
| 973| •••••••xlink:href="#linearGradient6757"
| 974| •••••••id="linearGradient6755-0-1"
| 975| •••••••gradientUnits="userSpaceOnUse"
| 976| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
| 977| •••••••x1="311.17889"
| 978| •••••••y1="235.71904"
| 979| •••••••x2="311.17889"
| 980| •••••••y2="226.8945"•/>
| 981| ••••<filter
| 982| •••••••inkscape:collect="always"
| 983| •••••••style="color-interpolation-filters:sRGB"
| 984| •••••••id="filter6891-2-2"
| 985| •••••••x="-0.091200002"
| 986| •••••••width="1.1824"
| 987| •••••••y="-0.091200002"
| 988| •••••••height="1.1824">
| 989| ••••••<feGaussianBlur
| 990| •••••••••inkscape:collect="always"
| 991| •••••••••stdDeviation="0.52024941"
| 992| •••••••••id="feGaussianBlur6893-5-0"•/>
| 993| ••••</filter>
| 994| ••••<linearGradient
| 995| •••••••inkscape:collect="always"
| 996| •••••••xlink:href="#linearGradient6757"
| 997| •••••••id="linearGradient5259-7-0"
| 998| •••••••gradientUnits="userSpaceOnUse"
| 999| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
|1000| •••••••x1="311.17889"
|1001| •••••••y1="222.02882"
|1002| •••••••x2="311.17889"
|1003| •••••••y2="232.05907"•/>
|1004| ••••<linearGradient
|1005| •••••••inkscape:collect="always"
|1006| •••••••xlink:href="#linearGradient6767"
|1007| •••••••id="linearGradient9898-7-7"
|1008| •••••••gradientUnits="userSpaceOnUse"
|1009| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
|1010| •••••••x1="311.03241"
|1011| •••••••y1="233.34361"
|1012| •••••••x2="312.46051"
|1013| •••••••y2="223.41736"•/>
|1014| ••••<linearGradient
|1015| •••••••inkscape:collect="always"
|1016| •••••••xlink:href="#linearGradient6767"
|1017| •••••••id="linearGradient6765-3-8"
|1018| •••••••gradientUnits="userSpaceOnUse"
|1019| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
|1020| •••••••x1="311.03241"
|1021| •••••••y1="233.34361"
|1022| •••••••x2="312.46051"
|1023| •••••••y2="223.41736"•/>
|1024| ••••<filter
|1025| •••••••inkscape:collect="always"
|1026| •••••••style="color-interpolation-filters:sRGB"
|1027| •••••••id="filter10986-3-6-9"
|1028| •••••••x="-0.065801784"
|1029| •••••••width="1.1316036"
|1030| •••••••y="-0.80123347"
|1031| •••••••height="2.6024671">
|1032| ••••••<feGaussianBlur
|1033| ••••••���••inkscape:collect="always"
|1034| •••••••••stdDeviation="0.70942548"
|1035| •••••••••id="feGaussianBlur10988-8-7-5"•/>
|1036| ••••</filter>
|1037| ••••<radialGradient
|1038| •••••••inkscape:collect="always"
|1039| •••••••xlink:href="#linearGradient6177"
|1040| •••••••id="radialGradient5255-8-1-5"
|1041| •••••••gradientUnits="userSpaceOnUse"
|1042| •••••••gradientTransform="translate(0,-0.0942412)"
|1043| •••••••cx="306.15732"
|1044| •••••••cy="224.96582"
|1045| •••••••fx="306.15732"
|1046| •••••••fy="224.96582"
|1047| •••••••r="7.9568801"•/>
|1048| ••••<radialGradient
|1049| •••••••inkscape:collect="always"
|1050| •••••••xlink:href="#linearGradient4814"
|1051| •••••••id="radialGradient5261-4-1-6"
|1052| •••••••gradientUnits="userSpaceOnUse"
|1053| •••••••gradientTransform="matrix(0.07004457,0.04044027,-0.04892429,0.08473934,345.70997,147.79151)"
|1054| •••••••cx="64.786438"
|1055| •••••••cy="868.7785"
|1056| •••••••fx="64.786438"
|1057| •••••••fy="868.7785"
|1058| •••••••r="60.941174"•/>
|1059| ••••<radialGradient
|1060| •••••••inkscape:collect="always"
|1061| •••••••xlink:href="#linearGradient6177"
|1062| •••••••id="radialGradient5263-5-0-6"
|1063| •••••••gradientUnits="userSpaceOnUse"
|1064| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
|1065| •••••••cx="113.59127"
|1066| •••••••cy="905.62823"
|1067| •••••••fx="113.59127"
|1068| •••••••fy="905.62823"
|1069| •••••••r="32.762299"•/>
|1070| ••••<linearGradient
|1071| •••••••inkscape:collect="always"
|1072| •••••••xlink:href="#linearGradient6757"
|1073| •••••••id="linearGradient4075"
|1074| •••••••gradientUnits="userSpaceOnUse"
|1075| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
|1076| •••••••x1="311.17889"
|1077| •••••••y1="222.02882"
|1078| •••••••x2="311.17889"
|1079| •••••••y2="232.05907"•/>
|1080| ••••<linearGradient
|1081| •••••••inkscape:collect="always"
|1082| •••••••xlink:href="#linearGradient6767"
|1083| •••••••id="linearGradient4077"
|1084| •••••••gradientUnits="userSpaceOnUse"
|1085| •••••••gradientTransform="matrix(0.86141858,0,0,0.86141858,43.098875,31.73519)"
|1086| •••••••x1="311.03241"
|1087| •••••••y1="233.34361"
|1088| •••••••x2="312.46051"
|1089| •••••••y2="223.41736"•/>
|1090| ••••<linearGradient
|1091| •••••••inkscape:collect="always"
|1092| •••••••xlink:href="#linearGradient4522"
|1093| •••••••id="linearGradient4090"
|1094| ••••���••gradientUnits="userSpaceOnUse"
|1095| •••••••gradientTransform="translate(0,-0.0942412)"
|1096| •••••••x1="305.12753"
|1097| •••••••y1="223.89174"
|1098| •••••••x2="315.69815"
|1099| •••••••y2="235.2532"•/>
|1100| ••••<linearGradient
|1101| •••••••inkscape:collect="always"
|1102| •••••••xlink:href="#linearGradient5185"
|1103| •••••••id="linearGradient4092"
|1104| •••••••gradientUnits="userSpaceOnUse"
|1105| •••••••gradientTransform="matrix(1.0595847,0,0,1.0595847,-18.530833,-13.64489)"
|1106| •••••••x1="311.17889"
|1107| •••••••y1="235.71904"
|1108| •••••••x2="311.17889"
|1109| •••••••y2="226.8945"•/>
|1110| ••••<linearGradient
|1111| •••••••inkscape:collect="always"
|1112| •••••••xlink:href="#linearGradient6757"
|1113| •••••••id="linearGradient4094"
|1114| •••••••gradientUnits="userSpaceOnUse"
|1115| •••••••gradientTransform="matrix(0.81155772,0,0,0.81173545,58.605544,-414.88742)"
|1116| •••••••x1="311.17889"
|1117| •••••••y1="235.71904"
|1118| •••••••x2="311.17889"
|1119| •••••••y2="226.8945"•/>
|1120| ••••<linearGradient
|1121| •••••••inkscape:collect="always"
|1122| •••••••xlink:href="#linearGradient6757"
|1123| •••••••id="linearGradient4096"
|1124| •••••••gradientUnits="userSpaceOnUse"
|1125| •••••••gradientTransform="matrix(1.0570649,0,0,1.0570847,-17.747078,-13.072327)"
|1126| •••••••x1="311.17889"
|1127| •••••••y1="222.02882"
|1128| •••••••x2="311.17889"
|1129| •••••••y2="232.05907"•/>
|1130| ••••<linearGradient
|1131| •••••••inkscape:collect="always"
|1132| •••••••xlink:href="#linearGradient6767"
|1133| •••••••id="linearGradient4098"
|1134| •••••••gradientUnits="userSpaceOnUse"
|1135| •••••••gradientTransform="matrix(0.8031246,0,0,0.80313737,61.2283,45.081586)"
|1136| •••••••x1="311.03241"
|1137| •••••••y1="233.34361"
|1138| •••••••x2="312.46051"
|1139| •••••••y2="223.41736"•/>
|1140| ••••<filter
|1141| •••••••inkscape:collect="always"
|1142| •••••••style="color-interpolation-filters:sRGB"
|1143| •••••••id="filter5085"
|1144| •••••••x="-0.068400824"
|1145| •••••••width="1.1368016"
|1146| •••••••y="-0.068399539"
|1147| •••••••height="1.1367991">
|1148| ••••••<feGaussianBlur
|1149| •••••••••inkscape:collect="always"
|1150| •••••••••stdDeviation="0.38926378"
|1151| •••••••••id="feGaussianBlur5087"•/>
|1152| ••••</filter>
|1153| ••••<filter
|1154| •••••••inkscape:collect="always"
|1155| •••••••style="color-interpolation-filters:sRGB"
|1156| •••••••id="filter5117"
|1157| •••••••x="-0.084000221"
|1158| •••••••width="1.1680004"
|1159| •••••••y="-0.084000221"
|1160| •••••••height="1.1680004">
|1161| ••••••<feGaussianBlur
|1162| •••••••••inkscape:collect="always"
|1163| •••••••••stdDeviation="0.47917835"
|1164| •••••••••id="feGaussianBlur5119"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1167| ••<metadata
|1168| •••••id="metadata4">
|1169| ••••<rdf:RDF>
|1170| ••••••<cc:Work
|1171| •••••••••rdf:about="">
|1172| ••••••••<dc:format>image/svg+xml</dc:format>
|1173| ••••••••<dc:type
|1174| •••••••••••rdf:resource="http://purl.org/dc/dcmitype/StillImage"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1180| ••••••••<dc:source•/>
|1181| ••••••••<cc:license
|1182| •••••••••••rdf:resource=""•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1185| ••••••••••<rdf:Bag•/>
|1186| ••••••••</dc:subject>
|1187| ••••••••<dc:date•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1190| ••••••••••••<dc:title•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1195| ••••••••••••<dc:title•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1198| ••••••••<dc:identifier•/>
|1199| ••••••••<dc:relation•/>
|1200| ••••••••<dc:language•/>
|1201| ••••••••<dc:coverage•/>
|1202| ••••••••<dc:description•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1205| ••••••••••••<dc:title•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1209| ••••••<cc:Work
|1210| •••••••••rdf:about="">
|1211| ••••••••<dc:format>image/svg+xml</dc:format>
|1212| ••••••••<dc:type
|1213| •••••••••••rdf:resource="http://purl.org/dc/dcmitype/StillImage"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1217| ••<g
|1218| •••••style="display:inline"
|1219| •••••inkscape:groupmode="layer"
|1220| •••••inkscape:label="artwork"
|1221| •••••id="layer1">
|1222| ••••<g
|1223| •••••••inkscape:groupmode="layer"
|1224| •••••••id="layer2"
|1225| •••••••inkscape:label="baseplate"
|1226| •••••••style="display:inline;opacity:1">
|1227| ••••••<rect
|1228| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#eeeeec;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"
|1229| •••••••••id="rect6284"
|1230| •••••••••width="48"
|1231| •••••••••height="48"
|1232| •••••••••x="296.0625"
|1233| •••••••••y="51.99633"
|1234| •••••••••inkscape:label="48x48"
|1235| •••••••••inkscape:export-xdpi="96"
|1236| •••••••••inkscape:export-ydpi="96"•/>
|1237| ••••••<rect
|1238| •••••••••inkscape:label="32x32"
|1239| •••••••••y="127.99634"
|1240| •••••••••x="303"
|1241| •••••••••height="32"
|1242| •••••••••width="32"
|1243| •••••••••id="rect6592"
|1244| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#eeeeec;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"
|1245| •••••••••inkscape:export-xdpi="96"
|1246| •••••••••inkscape:export-ydpi="96"•/>
|1247| ••••••<rect
|1248| •••••••••inkscape:label="24x24"
|1249| •••••••••y="178"
|1250| •••••••••x="302"
|1251| •••••••••height="24"
|1252| •••••••••width="24"
|1253| •••••••••id="rect5028"
|1254| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"•/>
|1255| ••••••<rect
|1256| •••••••••inkscape:label="16x16"
|1257| •••••••••y="221"
|1258| •••••••••x="303"
|1259| •••••••••height="16"
|1260| •••••••••width="16"
|1261| •••••••••id="rect6833"
|1262| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#fffbf1;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"•/>
|1263| ••••••<text
|1264| •••••••••id="context"
|1265| •••••••••inkscape:label="context"
|1266| •••••••••style="font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:18px;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans';display:inline;fill:#000000;fill-opacity:1;stroke:none;enable-background:new"
|1267| •••••••••x="31.87059"
|1268| •••••••••xml:space="preserve"
|1269| •••••••••y="18.860306"><tspan
|1270| •••••••••••id="tspan2716"
|1271| •••••••••••sodipodi:role="line"
|1272| •••••••••••x="31.87059"
|1273| •••••••••••y="18.860306"
|1274| •••••••••••style="font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans'">Apps</tspan></text>
|1275| ••••••<text
|1276| •••••••••id="icon-name"
|1277| •••••••••inkscape:label="icon-name"
|1278| •••••••••sodipodi:linespacing="125%"
|1279| •••••••••style="font-style:normal;font-variant:normal;font-weight:bold;font-stretch:normal;font-size:18px;line-height:125%;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans•Bold';text-align:start;writing-mode:lr-tb;text-anchor:start;display:inline;fill:#000000;fill-opacity:1;stroke:none;enable-background:new"
|1280| •••••••••x="302.87057"
|1281| •••••••••xml:space="preserve"
|1282| •••••••••y="18.860306"><tspan
|1283| •••••••••••id="tspan3023"
|1284| •••••••••••sodipodi:role="line"
|1285| •••••••••••x="302.87057"
|1286| •••••••••••y="18.860306"
|1287| •••••••••••style="font-style:normal;font-variant:normal;font-weight:bold;font-stretch:normal;font-size:18px;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans•Bold'">Lollypop</tspan></text>
|1288| ••••••<rect
|1289| •••••••••inkscape:label="256x256"
|1290| •••••••••y="32"
|1291| •••••••••x="20"
|1292| •••••••••height="256"
|1293| •••••••••width="256"
|1294| •••••••••id="rect6282"
|1295| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#eeeeec;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"
|1296| •••••••••inkscape:export-xdpi="96"
|1297| •••••••••inkscape:export-ydpi="96"•/>
|1298| ••••••<g
|1299| •••••••••transform="matrix(0.66578868,0,0,0.66675576,105.86235,93.19726)"
|1300| •••••••••style="display:inline;stroke-width:1.50088847;enable-background:new"
|1301| •••••••••id="g10990-7">
|1302| ••••••••<ellipse
|1303| •••••••••••transform="matrix(1.174163,0,0,1.8959367,-55.78659,-88.750895)"
|1304| •••••••••••ry="1.0625"
|1305| •••••••••••rx="12.9375"
|1306| •••••••••••cy="96.687508"
|1307| •••••••••••cx="320.3125"
|1308| •••••••••••id="path9902-8"
|1309| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:4.02376175;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986-3)"•/>
|1310| ••••••••<g
|1311| •••••••••••transform="matrix(2.8815724,0,0,2.8815724,-576.10652,-584.75884)"
|1312| ••••••���••••id="g5243-9"
|1313| •••••••••••style="stroke-width:1.50088847">
|1314| ••••••••••<circle
|1315| •••••••••••••r="7.4568801"
|1316| •••••••••••••cy="228.90576"
|1317| •••••••••••••cx="311"
|1318| •••••••••••••id="circle5245-0"
|1319| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255-8);fill-opacity:1;stroke:url(#linearGradient5257-2);stroke-width:0.52085739;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1320| ••••••••••<path
|1321| •••••••••••••inkscape:connector-curvature="0"
|1322| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261-4);fill-opacity:1;stroke:none;stroke-width:1.47375572;stroke-opacity:1;enable-background:new"
|1323| •••••••••••••d="m•309.6036,221.77878•c•-0.18772,0.0345•-0.37401,0.0764•-0.55846,0.12535•-0.2348,0.0651•-0.46619,0.14202•-0.69331,0.23028•-0.22708,0.0882•-0.44964,0.18786•-0.66678,0.29837•-0.21711,0.11053•-0.42857,0.23182•-0.63356,0.36346•-0.20506,0.13167•-0.40338,0.27354•-0.59426,0.42503•-0.19086,0.15144•-0.37403,0.31231•-0.54882,0.48203•-0.0225,0.0238•-0.0448,0.0478•-0.0669,0.0717•0.15918,1.09252•0.49822,2.09893•1.46702,3.18335•-0.32917,0.61068•-0.50172,1.29351•-0.50212,1.98728•10e-4,0.19845•0.017,0.39658•0.0465,0.59283•-1.39874,-0.63422•-2.16224,-1.69087•-2.75694,-2.96507•-0.027,0.0705•-0.0528,0.14134•-0.0777,0.2126•-0.0718,0.23275•-0.13229,0.46898•-0.18068,0.70775•-0.0484,0.23877•-0.0849,0.47982•-0.10922,0.72223•-0.0243,0.24245•-0.0365,0.48597•-0.0365,0.72964•-3e-5,0.17248•0.005,0.34489•0.0182,0.51693•0.0172,0.24307•0.0468,0.48511•0.088,0.72522•0.0382,0.21522•0.0863,0.42862•0.14359,0.63955•1.02639,0.40887•2.06843,0.61857•3.49315,0.32119•0.4708,0.76145•1.17295,1.35225•2.00367,1.68595•-1.24784,0.89326•-2.54358,1.02594•-3.94341,0.90428•0.0846,0.10194•0.1721,0.20141•0.26217,0.29851•0.16977,0.17477•0.34814,0.34098•0.5345,0.49793•0.18635,0.15697•0.38043,0.3045•0.5815,0.44208•0.20109,0.13757•0.40895,0.265•0.62277,0.3818•0.21383,0.11682•0.43336,0.22288•0.65778,0.31776•0.22443,0.0949•0.45351,0.17847•0.68628,0.25047•0.0879,0.0242•0.17647,0.0468•0.26531,0.0676•0.86494,-0.68421•1.56567,-1.48045•2.01957,-2.86013•0.89477,-0.0265•1.75759,-0.33844•2.46226,-0.89042•0.14911,1.5278•-0.38482,2.71663•-1.19108,3.86823•0.18772,-0.0345•0.37401,-0.0763•0.55845,-0.12536•0.23479,-0.0651•0.46619,-0.14202•0.69331,-0.23028•0.22709,-0.0882•0.44965,-0.18786•0.66678,-0.29837•0.21711,-0.11051•0.42858,-0.23182•0.63357,-0.36347•0.20505,-0.13164•0.40338,-0.27351•0.59426,-0.42501•0.19085,-0.15143•0.37403,-0.31233•0.54882,-0.48205•0.0225,-0.0239•0.0448,-0.0478•0.0669,-0.0717•-0.15918,-1.09254•-0.49822,-2.09893•-1.46701,-3.18334•0.32917,-0.61071•0.50171,-1.2935•0.50211,-1.98726•-0.001,-0.19848•-0.017,-0.39659•-0.0465,-0.59286•1.39874,0.63422•2.16223,1.69086•2.75694,2.96505•0.027,-0.0704•0.0528,-0.14132•0.0777,-0.21257•0.0718,-0.23276•0.13229,-0.469•0.18068,-0.70779•0.0484,-0.23875•0.0849,-0.47979•0.10922,-0.7222•0.0243,-0.24246•0.0364,-0.48599•0.0364,-0.72964•3e-5,-0.17249•-0.005,-0.3449•-0.0181,-0.51694•-0.0172,-0.24306•-0.0468,-0.4851•-0.088,-0.72522•-0.0384,-0.2162•-0.0865,-0.43054•-0.14424,-0.6424•-1.25785,-0.4483•-2.26072,-0.57373•-3.49331,-0.31955•-0.47081,-0.76085•-1.17261,-1.3512•-2.00286,-1.68474•1.24785,-0.89324•2.54358,-1.02596•3.94341,-0.90432•-0.0846,-0.10184•-0.17209,-0.20138•-0.26217,-0.29847•-0.16976,-0.1748•-0.34814,-0.34097•-0.5345,-0.49792•-0.18634,-0.15697•-0.38042,-0.30453•-0.5815,-0.4421•-0.20109,-0.13758•-0.40894,-0.265•-0.62277,-0.38181•-0.21382,-0.11681•-0.43335,-0.22287•-0.65777,-0.31775•-0.22444,-0.0949•-0.45352,-0.17848•-0.68629,-0.25046•-0.0872,-0.024•-0.175,-0.0465•-0.26309,-0.0672•-0.86543,0.68414•-1.56697,1.47995•-2.02141,2.85959•-0.89488,0.0264•-1.75786,0.33834•-2.46264,0.89043•-0.14911,-1.5278•0.38482,-2.71662•1.19109,-3.86823•z"
|1324| •••••••••••••id="path5249-3"
|1325| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|1326| ••••••••••<path
|1327| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263-5);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1.50088847;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1328| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|1329| •••••••••••••id="path5251-1"
|1330| •••••••••••••inkscape:connector-curvature="0"
|1331| •••••••••••••sodipodi:nodetypes="ccccccccccc"•/>
|1332| ••••••••••<circle
|1333| •••••••••••••transform="matrix(0.98295815,0,0,0.98295815,5.3000119,3.9025811)"
|1334| •••••••••••••r="6.845387"
|1335| •••••••••••••cy="229"
|1336| •••••••••••••cx="311"
|1337| •••••••••••••id="circle5253-2"
|1338| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient5265-6);stroke-width:1.04171491;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6749-6);enable-background:new"•/>
|1339| ••••••••••<circle
|1340| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient6755-0);stroke-width:2.32511067;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6891-2);enable-background:new"
|1341| •••••••••••••id="circle6753-5"
|1342| •••••••••••••cx="311"
|1343| •••••••••••••cy="229"
|1344| •••••••••••••r="6.845387"
|1345| •••••••••••••transform="matrix(0.89605621,0,0,-0.89605621,32.326515,434.19687)"•/>
|1346| ••••••••••<circle
|1347| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient5259-7);stroke-width:0.52393711;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1348| •••••••••••••id="circle5247-1"
|1349| •••••••••••••cx="311"
|1350| •••••••••••••cy="229.00005"
|1351| •••••••••••••r="7.2057347"•/>
|1352| ••••••••••<circle
|1353| •••••••••••••r="5.5651455"
|1354| •••••••••••••cy="229.00003"
|1355| •••••••••••••cx="311"
|1356| •••••••••••••id="circle6763-2"
|1357| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient9898-7);stroke-width:0.52393705;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1358| ••••••••••<circle
|1359| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient6765-3);stroke-width:0.52393705;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1360| •••••••••••••id="circle6895-7"
|1361| •••••••••••••cx="311"
|1362| •••••••••••••cy="229.00003"
|1363| •••••••••••••r="5.5651455"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1366| ••••••<g
|1367| •••••••••transform="matrix(0.50066419,0,0,0.50195661,153.78603,151.80922)"
|1368| •••••••••style="display:inline;stroke-width:1.99477386;enable-background:new"
|1369| •••••••••id="g10990-7-0">
|1370| ••••••••<ellipse
|1371| •••••••••••transform="matrix(1.174163,0,0,1.8959367,-55.78659,-88.750895)"
|1372| •••••••••••ry="1.0625"
|1373| •••••••••••rx="12.9375"
|1374| •••••••••••cy="96.687508"
|1375| •••••••••••cx="320.3125"
|1376| •••••••••••id="path9902-8-6"
|1377| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:5.34782887;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986-3-6)"•/>
|1378| ••••••••<g
|1379| •••••••••••transform="matrix(2.8815724,0,0,2.8815724,-576.10652,-584.75884)"
|1380| •••••••••••id="g5243-9-0"
|1381| •••••••••••style="stroke-width:1.99477386">
|1382| ••••••••••<circle
|1383| •••••••••••••r="7.4568801"
|1384| •••••••••••••cy="228.90576"
|1385| •••••••••••••cx="311"
|1386| •••••••••••••id="circle5245-0-1"
|1387| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255-8-1);fill-opacity:1;stroke:url(#linearGradient5257-2-9);stroke-width:0.69225174;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1388| ••••••••••<path
|1389| •••••••••••••inkscape:connector-curvature="0"
|1390| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261-4-1);fill-opacity:1;stroke:none;stroke-width:1.9587127;stroke-opacity:1;enable-background:new"
|1391| •••••••••••••d="m•309.6036,221.77878•c•-0.18772,0.0345•-0.37401,0.0764•-0.55846,0.12535•-0.2348,0.0651•-0.46619,0.14202•-0.69331,0.23028•-0.22708,0.0882•-0.44964,0.18786•-0.66678,0.29837•-0.21711,0.11053•-0.42857,0.23182•-0.63356,0.36346•-0.20506,0.13167•-0.40338,0.27354•-0.59426,0.42503•-0.19086,0.15144•-0.37403,0.31231•-0.54882,0.48203•-0.0225,0.0238•-0.0448,0.0478•-0.0669,0.0717•0.15918,1.09252•0.49822,2.09893•1.46702,3.18335•-0.32917,0.61068•-0.50172,1.29351•-0.50212,1.98728•10e-4,0.19845•0.017,0.39658•0.0465,0.59283•-1.39874,-0.63422•-2.16224,-1.69087•-2.75694,-2.96507•-0.027,0.0705•-0.0528,0.14134•-0.0777,0.2126•-0.0718,0.23275•-0.13229,0.46898•-0.18068,0.70775•-0.0484,0.23877•-0.0849,0.47982•-0.10922,0.72223•-0.0243,0.24245•-0.0365,0.48597•-0.0365,0.72964•-3e-5,0.17248•0.005,0.34489•0.0182,0.51693•0.0172,0.24307•0.0468,0.48511•0.088,0.72522•0.0382,0.21522•0.0863,0.42862•0.14359,0.63955•1.02639,0.40887•2.06843,0.61857•3.49315,0.32119•0.4708,0.76145•1.17295,1.35225•2.00367,1.68595•-1.24784,0.89326•-2.54358,1.02594•-3.94341,0.90428•0.0846,0.10194•0.1721,0.20141•0.26217,0.29851•0.16977,0.17477•0.34814,0.34098•0.5345,0.49793•0.18635,0.15697•0.38043,0.3045•0.5815,0.44208•0.20109,0.13757•0.40895,0.265•0.62277,0.3818•0.21383,0.11682•0.43336,0.22288•0.65778,0.31776•0.22443,0.0949•0.45351,0.17847•0.68628,0.25047•0.0879,0.0242•0.17647,0.0468•0.26531,0.0676•0.86494,-0.68421•1.56567,-1.48045•2.01957,-2.86013•0.89477,-0.0265•1.75759,-0.33844•2.46226,-0.89042•0.14911,1.5278•-0.38482,2.71663•-1.19108,3.86823•0.18772,-0.0345•0.37401,-0.0763•0.55845,-0.12536•0.23479,-0.0651•0.46619,-0.14202•0.69331,-0.23028•0.22709,-0.0882•0.44965,-0.18786•0.66678,-0.29837•0.21711,-0.11051•0.42858,-0.23182•0.63357,-0.36347•0.20505,-0.13164•0.40338,-0.27351•0.59426,-0.42501•0.19085,-0.15143•0.37403,-0.31233•0.54882,-0.48205•0.0225,-0.0239•0.0448,-0.0478•0.0669,-0.0717•-0.15918,-1.09254•-0.49822,-2.09893•-1.46701,-3.18334•0.32917,-0.61071•0.50171,-1.2935•0.50211,-1.98726•-0.001,-0.19848•-0.017,-0.39659•-0.0465,-0.59286•1.39874,0.63422•2.16223,1.69086•2.75694,2.96505•0.027,-0.0704•0.0528,-0.14132•0.0777,-0.21257•0.0718,-0.23276•0.13229,-0.469•0.18068,-0.70779•0.0484,-0.23875•0.0849,-0.47979•0.10922,-0.7222•0.0243,-0.24246•0.0364,-0.48599•0.0364,-0.72964•3e-5,-0.17249•-0.005,-0.3449•-0.0181,-0.51694•-0.0172,-0.24306•-0.0468,-0.4851•-0.088,-0.72522•-0.0384,-0.2162•-0.0865,-0.43054•-0.14424,-0.6424•-1.25785,-0.4483•-2.26072,-0.57373•-3.49331,-0.31955•-0.47081,-0.76085•-1.17261,-1.3512•-2.00286,-1.68474•1.24785,-0.89324•2.54358,-1.02596•3.94341,-0.90432•-0.0846,-0.10184•-0.17209,-0.20138•-0.26217,-0.29847•-0.16976,-0.1748•-0.34814,-0.34097•-0.5345,-0.49792•-0.18634,-0.15697•-0.38042,-0.30453•-0.5815,-0.4421•-0.20109,-0.13758•-0.40894,-0.265•-0.62277,-0.38181•-0.21382,-0.11681•-0.43335,-0.22287•-0.65777,-0.31775•-0.22444,-0.0949•-0.45352,-0.17848•-0.68629,-0.25046•-0.0872,-0.024•-0.175,-0.0465•-0.26309,-0.0672•-0.86543,0.68414•-1.56697,1.47995•-2.02141,2.85959•-0.89488,0.0264•-1.75786,0.33834•-2.46264,0.89043•-0.14911,-1.5278•0.38482,-2.71662•1.19109,-3.86823•z"
|1392| •••••••••••••id="path5249-3-9"
|1393| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|1394| ••••••••••<path
|1395| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263-5-0);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1.99477386;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1396| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|1397| •••••••••••••id="path5251-1-9"
|1398| •••••••••••••inkscape:connector-curvature="0"
|1399| •••••••••••••sodipodi:nodetypes="ccccccccccc"•/>
|1400| ••••••••••<circle
|1401| •••••••••••••transform="matrix(0.98295815,0,0,0.98295815,5.3000119,3.9025811)"
|1402| •••••••••••••r="6.845387"
|1403| •••••••••••••cy="229"
|1404| •••••••••••••cx="311"
|1405| •••••••••••••id="circle5253-2-9"
|1406| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient5265-6-9);stroke-width:1.38450372;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6749-6-9);enable-background:new"•/>
|1407| •••••���••••<circle
|1408| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient6755-0-1);stroke-width:3.09021616;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6891-2-2);enable-background:new"
|1409| •••••••••••••id="circle6753-5-8"
|1410| •••••••••••••cx="311"
|1411| •••••••••••••cy="229"
|1412| •••••••••••••r="6.845387"
|1413| •••••••••••••transform="matrix(0.89605621,0,0,-0.89605621,32.326515,434.19687)"•/>
|1414| ••••••••••<circle
|1415| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient5259-7-0);stroke-width:0.69634491;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1416| •••••••••••••id="circle5247-1-0"
|1417| •••••••••••••cx="311"
|1418| •••••••••••••cy="229.00005"
|1419| •••••••••••••r="7.2057347"•/>
|1420| ••••••••••<circle
|1421| •••••••••••••r="5.5651455"
|1422| •••••••••••••cy="229.00003"
|1423| •••••••••••••cx="311"
|1424| •••••••••••••id="circle6763-2-1"
|1425| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient9898-7-7);stroke-width:0.69634479;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1426| ••••••••••<circle
|1427| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient6765-3-8);stroke-width:0.69634479;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1428| •••••••••••••id="circle6895-7-8"
|1429| •••••••••••••cx="311"
|1430| •••••••••••••cy="229.00003"
|1431| •••••••••••••r="5.5651455"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1434| ••••••<g
|1435| •••••••••transform="matrix(0.32582701,0,0,0.32732602,206.52365,204.03121)"
|1436| •••••••••style="display:inline;stroke-width:3.06207776;enable-background:new"
|1437| •••••••••id="g10990-7-0-4">
|1438| ••••••••<ellipse
|1439| •••••••••••transform="matrix(1.174163,0,0,1.8959367,-55.78659,-88.750895)"
|1440| •••••••••••ry="1.0625"
|1441| •••••••••••rx="12.9375"
|1442| •••••••••••cy="96.687508"
|1443| •••••••••••cx="320.3125"
|1444| •••••••••••id="path9902-8-6-5"
|1445| •���•••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:8.20918465;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986-3-6-9)"•/>
|1446| ••••••••<g
|1447| •••••••••••transform="matrix(2.8815724,0,0,2.8815724,-576.10652,-584.75884)"
|1448| •••••••••••id="g5243-9-0-0"
|1449| •••••••••••style="stroke-width:3.06207776">
|1450| ••••••••••<circle
|1451| •••••••••••••r="7.4568801"
|1452| •••••••••••••cy="228.90576"
|1453| •••••••••••••cx="311"
|1454| •••••••••••••id="circle5245-0-1-1"
|1455| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255-8-1-5);fill-opacity:1;stroke:url(#linearGradient4090);stroke-width:1.06264102;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1456| ••••••••••<path
|1457| •••••••••••••inkscape:connector-curvature="0"
|1458| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261-4-1-6);fill-opacity:1;stroke:none;stroke-width:3.00672197;stroke-opacity:1;enable-background:new"
|1459| •••••••••••••d="m•309.61273,221.82563•c•-0.1865,0.0343•-0.37157,0.0759•-0.55481,0.12453•-0.23327,0.0647•-0.46314,0.14109•-0.68878,0.22878•-0.2256,0.0876•-0.4467,0.18663•-0.66242,0.29642•-0.21569,0.1098•-0.42577,0.2303•-0.62942,0.36108•-0.20372,0.13081•-0.40074,0.27175•-0.59037,0.42225•-0.18962,0.15045•-0.37159,0.31027•-0.54524,0.47888•-0.0224,0.0237•-0.0445,0.0475•-0.0665,0.0712•0.15814,1.08538•0.49496,2.08521•1.45743,3.16254•-0.32702,0.60669•-0.49844,1.28505•-0.49884,1.97429•0.001,0.19715•0.0169,0.39399•0.0462,0.58895•-1.3896,-0.63007•-2.1481,-1.67981•-2.73892,-2.94568•-0.0268,0.07•-0.0525,0.14041•-0.0772,0.21121•-0.0713,0.23123•-0.13142,0.46591•-0.1795,0.70312•-0.0481,0.23721•-0.0843,0.47668•-0.1085,0.71751•-0.0241,0.24086•-0.0363,0.48279•-0.0363,0.72487•-3e-5,0.17135•0.005,0.34263•0.0181,0.51355•0.0171,0.24148•0.0465,0.48194•0.0874,0.72048•0.038,0.21381•0.0857,0.42582•0.14265,0.63537•1.01968,0.40619•2.05491,0.61452•3.47032,0.31909•0.46772,0.75647•1.16528,1.34341•1.99057,1.67493•-1.23969,0.88742•-2.52696,1.01923•-3.91763,0.89836•0.084,0.10128•0.17097,0.2001•0.26045,0.29656•0.16866,0.17363•0.34587,0.33875•0.53101,0.49468•0.18513,0.15594•0.37794,0.30251•0.5777,0.43919•0.19977,0.13667•0.40627,0.26326•0.6187,0.3793•0.21243,0.11606•0.43052,0.22142•0.65347,0.31568•0.22297,0.0943•0.45055,0.17731•0.6818,0.24884•0.0873,0.024•0.17531,0.0465•0.26357,0.0671•0.85929,-0.67973•1.55544,-1.47077•2.00637,-2.84143•0.88892,-0.0263•1.7461,-0.33623•2.44616,-0.8846•0.14814,1.51781•-0.3823,2.69887•-1.18329,3.84294•0.18649,-0.0343•0.37156,-0.0758•0.5548,-0.12454•0.23325,-0.0647•0.46314,-0.14109���0.68878,-0.22877•0.2256,-0.0876•0.44671,-0.18663•0.66242,-0.29642•0.21569,-0.10979•0.42578,-0.2303•0.62943,-0.36109•0.2037,-0.13078•0.40074,-0.27173•0.59037,-0.42224•0.1896,-0.15044•0.37158,-0.31028•0.54523,-0.47889•0.0224,-0.0238•0.0445,-0.0475•0.0665,-0.0712•-0.15813,-1.08539•-0.49496,-2.0852•-1.45741,-3.16252•0.32701,-0.60672•0.49843,-1.28505•0.49882,-1.97427•-9.9e-4,-0.19718•-0.0169,-0.394•-0.0462,-0.58899•1.38959,0.63008•2.14809,1.67981•2.73891,2.94567•0.0268,-0.0699•0.0525,-0.1404•0.0772,-0.21118•0.0713,-0.23124•0.13142,-0.46593•0.17949,-0.70316•0.0481,-0.23719•0.0843,-0.47666•0.10851,-0.71748•0.0241,-0.24088•0.0362,-0.48281•0.0362,-0.72487•3e-5,-0.17136•-0.005,-0.34265•-0.018,-0.51356•-0.0171,-0.24147•-0.0465,-0.48193•-0.0874,-0.72048•-0.0382,-0.21479•-0.0859,-0.42773•-0.1433,-0.6382•-1.24963,-0.44537•-2.24594,-0.56998•-3.47047,-0.31746•-0.46774,-0.75588•-1.16495,-1.34237•-1.98977,-1.67373•1.23969,-0.8874•2.52695,-1.01925•3.91763,-0.89841•-0.084,-0.10117•-0.17097,-0.20006•-0.26046,-0.29651•-0.16865,-0.17366•-0.34586,-0.33875•-0.531,-0.49467•-0.18512,-0.15594•-0.37793,-0.30254•-0.5777,-0.43921•-0.19978,-0.13668•-0.40627,-0.26327•-0.6187,-0.37931•-0.21242,-0.11605•-0.43052,-0.22142•-0.65347,-0.31568•-0.22297,-0.0943•-0.45055,-0.17731•-0.6818,-0.24882•-0.0866,-0.0238•-0.17386,-0.0462•-0.26137,-0.0668•-0.85977,0.67967•-1.55673,1.47028•-2.0082,2.8409•-0.88903,0.0262•-1.74636,0.33612•-2.44654,0.8846•-0.14813,-1.51781•0.38231,-2.69885•1.18331,-3.84294•z"
|1460| •••••••••••••id="path5249-3-9-5"
|1461| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|1462| ••••••••••<path
|1463| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263-5-0-6);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:3.06207776;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1464| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|1465| •••••••••••••id="path5251-1-9-9"
|1466| •••••••••••••inkscape:connector-curvature="0"
|1467| •••••••••••••sodipodi:nodetypes="ccccccccccc"•/>
|1468| ••••••••••<circle
|1469| •••••••••••••transform="matrix(0.98295815,0,0,0.98295815,5.3000119,3.9025811)"
|1470| •••••••••••••r="6.845387"
|1471| •••••••••••••cy="229"
|1472| •••••••••••••cx="311"
|1473| •••••••••••••id="circle5253-2-9-0"
|1474| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient4092);stroke-width:2.12528253;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new;filter:url(#filter5117)"•/>
|1475| ••••••••••<ellipse
|1476| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient4094);stroke-width:4.25056505;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1477| •••••••••••••id="circle6753-5-8-1"
|1478| •••••••••••••cx="311"
|1479| •••••••••••••cy="-229"
|1480| •••••••••••••transform="scale(1,-1)"
|1481| ••••••���••••••rx="5.2430224"
|1482| •••••••••••••ry="5.2441711"•/>
|1483| ••••••••••<ellipse
|1484| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient4096);stroke-width:1.06892431;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new;filter:url(#filter5085)"
|1485| •••••••••••••id="circle5247-1-0-6"
|1486| •••••••••••••cx="311"
|1487| •••••••••••••cy="229.00005"
|1488| •••••••••••••rx="6.8291068"
|1489| •••••••••••••ry="6.8292351"•/>
|1490| ••••••••••<ellipse
|1491| •••••••••••••cy="229.00003"
|1492| •••••••••••••cx="311"
|1493| •••••••••••••id="circle6763-2-1-2"
|1494| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient4098);stroke-width:0.53132063;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1495| •••••••••••••rx="5.1885405"
|1496| •••••••••••••ry="5.188623"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
|1500| ••••<g
|1501| •••••••inkscape:groupmode="layer"
|1502| •••••••id="layer4"
|1503| •••••••inkscape:label="smallsizes"
|1504| •••••••style="display:inline">
|1505| ••••••<g
|1506| •••••••••id="g6154"
|1507| •••••••••style="fill:#ffffff"
|1508| •••••••••transform="matrix(1.25,0,0,1.25,-78,-47.25)"•/>
|1509| ••••</g>
|1510| ••••<g
|1511| •••••••inkscape:groupmode="layer"
|1512| •••••••id="layer5"
|1513| •••••••inkscape:label="hires"
|1514| •••••••style="display:inline">
|1515| ••••••<g
|1516| •••••••••id="g8198"
|1517| •••••••••transform="matrix(5.0928038,0,0,2.2388776,20.301687,129.4805)"
|1518| •••••••••style="opacity:0.4"•/>
|1519| ••••••<g
|1520| •••••••••id="g8230"
|1521| •••••••••inkscape:label="base"
|1522| •••••••••style="display:inline"
|1523| •••••••••transform="matrix(4.8890868,0,0,4.8890868,322.06038,251.81989)"•/>
|1524| ••••••<g
|1525| •••••••••transform="matrix(0.99402896,0,0,0.99401918,20.494722,-763.33485)"
|1526| •••••••••id="g6843">
|1527| ••••••••<circle
|1528| •••••••••••transform="matrix(0.93986699,0,0,0.60194847,7.697022,413.235)"
|1529| •••••••••••style="opacity:1;fill:url(#radialGradient5912);fill-opacity:1;stroke:none;stroke-opacity:1;filter:url(#filter6207)"
|1530| •••••••••••id="circle5888"
|1531| •••••••••••cx="128"
|1532| •••••••••••cy="925.34332"
|1533| •••••••••••r="119.46284"•/>
|1534| ••••••••<ellipse
|1535| •••••••••••transform="matrix(2.0902484,0,0,1.5665903,-143.00603,-592.58778)"
|1536| •••••••••••style="opacity:0.5473251;fill:#000000;fill-opacity:0.22448982;stroke:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.90476194;filter:url(#filter5012)"
|1537| •••••••••••id="ellipse5018"
|1538| •••••••••••cx="131.1683"
|1539| •••••••••••cy="1042.3517"
|1540| •••••••••••rx="27.930717"
|1541| •••••••••••ry="2.4748738"•/>
|1542| ••••••••<ellipse
|1543| •••••••••••transform="matrix(1.2924873,0,0,0.87235665,-38.365062,132.86876)"
|1544| •••••••••••ry="2.4748738"
|1545| •••••••••••rx="27.930717"
|1546| •••••••••••cy="1040.9376"
|1547| •••••••••••cx="131.1683"
|1548| •••••••••••id="path4983"
|1549| •••••••••••style="opacity:0.5473251;fill:#000000;fill-opacity:0.57823127;stroke:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.90476194;filter:url(#filter5012)"•/>
|1550| ••••••••<ellipse
|1551| •••••••••••transform="matrix(0.92509203,0,0,0.92509203,9.825551,77.97452)"
|1552| •••••••••••style="opacity:0.66300001;fill:#ff3980;fill-opacity:1;stroke:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.90476194;filter:url(#filter5012)"
|1553| •••••••••••id="ellipse5020"
|1554| •••••••••••cx="131.1683"
|1555| •••••••••••cy="1040.9376"
|1556| •••••••••••rx="27.930717"
|1557| •••••••••••ry="2.4748738"•/>
|1558| ••••••••<circle
|1559| •••••••••••r="119.64068"
|1560| •••••••••••cy="923.43225"
|1561| •••••••••••cx="127.91108"
|1562| •••••••••••id="path5128"
|1563| •••••••••••style="opacity:1;fill:url(#radialGradient5136);fill-opacity:1;stroke:none;stroke-width:1.00148869;stroke-opacity:1"•/>
|1564| ••••••••<path
|1565| •••••••••••sodipodi:nodetypes="ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
|1566| •••••••••••id="circle5142"
|1567| •••••••••••d="m•105.17325,806.18572•c•-3.06859,0.56361•-6.11393,1.24721•-9.129005,2.04923•-3.838255,1.06506•-7.62084,2.32142•-11.333578,3.76438•-3.712189,1.44307•-7.34989,3.07087•-10.899472,4.87732•-3.549153,1.80656•-7.005749,3.78947•-10.35684,5.94129•-3.351877,2.15253•-6.593991,4.47137•-9.714191,6.94783•-3.119992,2.47544•-6.114241,5.10535•-8.971529,7.87988•-0.367219,0.38909•-0.731819,0.78065•-1.093777,1.17464•2.60205,17.85956•16.832359,40.03752•30.863064,55.74236•-4.76734,8.84435•-7.265993,18.73329•-7.272057,28.78068•0.02104,2.87431•0.246096,5.7435•0.673482,8.58593•-20.257302,-9.18513•-43.077023,-26.53494•-52.798465,-47.36396•-0.440667,1.15171•-0.863474,2.31018•-1.268271,3.47498•-1.176789,3.80495•-2.162562,7.66637•-2.953625,11.56979•-0.79154,3.90311•-1.3874065,7.84335•-1.7853678,11.80598•-0.39733,3.96334•-0.5961891,7.94407•-0.5958321,11.92728•-4.394e-4,2.81936•0.098928,5.63785•0.2979155,8.45018•0.282275,3.97319•0.763088,7.92978•1.4406374,11.85493•0.625626,3.51826•1.408798,7.00668•2.347153,10.45473•16.778133,6.68355•43.114514,5.45001•63.748015,1.14301•6.818545,11.02763•16.987182,19.58379•29.018153,24.41667•-18.071844,12.93645•-44.490188,24.02095•-67.37308,22.03245•1.384097,1.665•2.813203,3.2921•4.285735,4.8794•2.774977,2.8571•5.691103,5.5737•8.737453,8.1395•3.046107,2.5658•6.218619,4.9777•9.505651,7.2266•3.287242,2.2488•6.684891,4.3319•10.180217,6.2413•3.495379,1.9096•7.084075,3.6433•10.752641,5.1944•3.66896,1.5509•7.413193,2.9174•11.218668,4.0942•1.438565,0.3959•2.884421,0.7648•4.336807,1.1066•14.138748,-11.1844•26.206378,-34.5828•32.780368,-54.56406•12.95816,-0.38251•25.45395,-4.90132•35.65955,-12.89544•2.15922,22.12638•-1.46693,50.5581•-14.64692,69.3832•3.06859,-0.5636•6.11393,-1.2473•9.129,-2.0493•3.83826,-1.0651•7.62084,-2.3214•11.33358,-3.7644•3.71219,-1.4431•7.34989,-3.0709•10.89947,-4.8773•3.54915,-1.8066•7.00575,-3.7895•10.35684,-5.9413•3.35188,-2.1525•6.59399,-4.4714•9.71419,-6.9478•3.11999,-2.4754•6.11424,-5.1054•8.97153,-7.8799•0.36722,-0.3891•0.73182,-0.7806•1.09378,-1.1746•-2.60204,-17.85957•-16.83236,-40.03755•-30.86307,-55.74238•4.76735,-8.84435•7.266,-18.7333•7.27207,-28.78069•-0.021,-2.8743•-0.24611,-5.74349•-0.6735,-8.58592•20.25731,9.18513•43.07704,26.53494•52.79848,47.36396•0.44067,-1.15171•0.86347,-2.31018•1.26827,-3.47499•1.17679,-3.80495•2.16256,-7.66636•2.95362,-11.56978•0.79154,-3.90311•1.38741,-7.84335•1.78537,-11.80598•0.39733,-3.96334•0.59619,-7.94408•0.59583,-11.92729•4.4e-4,-2.81936•-0.0989,-5.63784•-0.29791,-8.45017•-0.28228,-3.97319•-0.76309,-7.92978•-1.44064,-11.85493•-0.62776,-3.53416•-1.41449,-7.03823•-2.35779,-10.50154•-20.56165,-7.32804•-45.89823,-4.79548•-63.74906,-1.11372•-6.81835,-11.01918•-16.98234,-19.56874•-29.00647,-24.39915•18.07184,-12.93645•44.49019,-24.02091•67.37307,-22.03241•-1.38409,-1.66502•-2.8132,-3.2921•-4.28573,-4.87944•-2.77498,-2.85712•-5.6911,-5.57368•-8.73745,-8.13949•-3.04611,-2.56581•-6.21862,-4.97769•-9.50565,-7.22659•-3.28724,-2.24885•-6.68489,-4.3319•-10.18022,-6.24135•-3.49538,-1.90963•-7.08407,-3.64325•-10.75264,-5.19438•-3.66896,-1.55092•-7.41319,-2.91736•-11.21867,-4.09421•-1.42662,-0.39262•-2.86041,-0.75869•-4.30063,-1.09804•-14.14688,11.18369•-26.2293,34.57475•-32.8107,54.55552•-12.96018,0.38127•-25.4582,4.90015•-35.665394,12.89544•-2.15922,-22.12637•1.466931,-50.55807•14.646924,-69.38315•z"
|1568| •••••••••••style="opacity:1;fill:url(#radialGradient5450);fill-opacity:1;stroke:none;stroke-opacity:1"
|1569| •••••���•••••inkscape:connector-curvature="0"•/>
|1570| ••••••••<ellipse
|1571| •••••••••••transform="matrix(1.0878997,0,0,1.0878997,-11.25116,-82.269989)"
|1572| •••••••••••ry="104.47059"
|1573| •••••••••••rx="109.64706"
|1574| •••••••••••clip-path="url(#clipPath5154)"
|1575| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient5442);stroke-width:16.0961895;stroke-opacity:1;filter:url(#filter5432)"
|1576| •••••••••••id="circle5150"
|1577| •••••••••••cx="128"
|1578| •••••••••••cy="924.36218"•/>
|1579| ••••••••<path
|1580| •••••••••••transform="matrix(1.1715126,0,0,1.1715836,-21.953608,-159.527)"
|1581| •••••••••••sodipodi:nodetypes="csc"
|1582| •••••••••••inkscape:connector-curvature="0"
|1583| •••••••••••id="circle5654"
|1584| •••••••••••d="M•43.448242,924.36218•C•43.448241,877.66553•81.303353,839.81042•128,839.81042•c•46.69665,0•84.55176,37.85511•84.55176,84.55176"
|1585| •••••••••••style="opacity:0.61299995;fill:none;fill-opacity:1;stroke:url(#radialGradient6007);stroke-width:7.48460388;stroke-linecap:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter5759)"•/>
|1586| ••••••••<path
|1587| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:none;fill-opacity:1;fill-rule:nonzero;stroke:url(#linearGradient6198);stroke-width:3.01803589;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1588| •••••••••••d="m•106.16138,887.65367•c•-2.31266,-0.054•-4.2168,1.80513•-4.21754,4.11776•l•0,33.62193•0,33.62192•c•-3e-5,3.17143•3.43384,5.15384•6.18143,3.56859•l•29.1243,-16.81096•29.12631,-16.81097•c•2.74619,-1.58612•2.74619,-5.54903•0,-7.13515•l•-29.12631,-16.81096•-29.1243,-16.81097•c•-0.5981,-0.34534•-1.2734,-0.53488•-1.96389,-0.55119•z"
|1589| •••••••••••id="path6190"
|1590| •••••••••••inkscape:connector-curvature="0"
|1591| •••••••••••sodipodi:nodetypes="ccccccccccc"•/>
|1592| ••••••••<path
|1593| •���•••••••••sodipodi:nodetypes="ccccccccccc"
|1594| •••••••••••inkscape:connector-curvature="0"
|1595| •••••••••••id="path6015"
|1596| •••••••••••d="m•106.16138,887.65367•c•-2.31266,-0.054•-4.2168,1.80513•-4.21754,4.11776•l•0,33.62193•0,33.62192•c•-3e-5,3.17143•3.43384,5.15384•6.18143,3.56859•l•29.1243,-16.81096•29.12631,-16.81097•c•2.74619,-1.58612•2.74619,-5.54903•0,-7.13515•l•-29.12631,-16.81096•-29.1243,-16.81097•c•-0.5981,-0.34534•-1.2734,-0.53488•-1.96389,-0.55119•z"
|1597| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient6208);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"•/>
|1598| ••••••••<ellipse
|1599| •••••••••••cy="924.36218"
|1600| •••••••••••cx="128"
|1601| •••••••••••id="ellipse6020"
|1602| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient6064);stroke-width:3.01803565;stroke-opacity:0.35606061;filter:url(#filter6054)"
|1603| •••••••••••clip-path="url(#clipPath5154)"
|1604| •••••••••••rx="109.64706"
|1605| •••••••••••ry="104.47059"
|1606| •••••••••••transform="matrix(1.0812339,0,0,1.0939171,-10.397945,-87.337177)"•/>
|1607| ••••••••<path
|1608| •••••••••••transform="matrix(1.0562455,0,0,1.0559424,-7.6024189,-51.76826)"
|1609| •••••••••••inkscape:connector-curvature="0"
|1610| •••••••••••id="path4675"
|1611| •••••••••••d="m•113.3714,898.92525•c•-1.62147,-0.0378•-2.95611,1.26612•-2.95662,2.88803•l•0,23.58047•0,23.57857•c•-2e-5,1.57211•1.20532,2.70773•2.59084,2.85755•l•0,-18.63312•0,-23.58047•c•5.1e-4,-1.62191•1.33514,-2.92587•2.95661,-2.88803•0.48411,0.0114•0.95801,0.14454•1.37734,0.38673•l•20.42004,11.79023•16.6995,9.64136•1.12967,-0.65151•c•1.92541,-1.11238•1.92541,-3.89023•0,-5.00261•l•-20.42193,-11.79024•-20.41812,-11.79023•c•-0.41933,-0.24221•-0.89323,-0.37529•-1.37733,-0.38673•z"
|1612| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:0.403;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#linearGradient4812);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:0.74055547;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;filter:url(#filter4983);color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"•/>
|1613| ••••••••<path
|1614| •••••••••••transform="matrix(1.0302364,0,0,1.0299407,-3.4803215,-28.583242)"
|1615| •••••••••••clip-path="url(#clipPath4688)"
|1616| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:0.181;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:none;fill-opacity:1;fill-rule:nonzero;stroke:#830131;stroke-width:3.9065063;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;filter:url(#filter4786);color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1617| •••••••••••d="m•106.42383,889.60156•c•-2.2448,-0.0524•-4.09304,1.75264•-4.09375,3.99805•l•0,32.64453•0,32.64453•c•-4e-5,3.07923•3.33305,5.004•6,3.46485•l•28.26953,-16.32227•28.27148,-16.32227•c•2.66559,-1.54001•2.66559,-5.38772•0,-6.92773•l•-28.27148,-16.32227•-28.26953,-16.32226•c•-0.58054,-0.3353•-1.23603,-0.51932•-1.90625,-0.53516•z"
|1618| •••••••••••id="path4684"
|1619| •••••••••••inkscape:connector-curvature="0"
|1620| •••••••••••sodipodi:nodetypes="ccccccccccc"•/>
|1621| ••••••••<ellipse
|1622| •••••••••••ry="111.06313"
|1623| •••••••••••rx="108.72923"
|1624| •••••••••••transform="matrix(1.0987567,0,0,1.0711674,-12.640858,-66.803272)"
|1625| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient4696);stroke-width:5.56384325;stroke-opacity:1;filter:url(#filter4686)"
|1626| •••••••••••id="circle4558"
|1627| •••••••••••cx="128"
|1628| •••••••••••cy="924.36218"
|1629| •••••••••••clip-path="url(#clipPath4564)"•/>
|1630| ••••••••<ellipse
|1631| •••••••••••transform="matrix(0.32105564,0.6625046,-0.6625046,0.32105564,-9.500225,238.17757)"
|1632| •••••••••••ry="23.75"
|1633| •••••••••••rx="17"
|1634| •••••••••••cy="294.77469"
|1635| •••••••••••cx="795.15753"
|1636| •••••••••••id="path4716"
|1637| •••••••••••style="opacity:0.56800022;fill:#ffffff;fill-opacity:0.83673473;stroke:none;stroke-width:4;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0;filter:url(#filter4647)"•/>
|1638| ••••••••<circle
|1639| •••••••••••transform="matrix(1.0752541,0,0,1.0753193,-9.6325228,-69.448332)"
|1640| •••••••••••r="92.086327"
|1641| •••••••••••cy="923.83844"
|1642| •••••••••••cx="127.99999"
|1643| •••••••••••id="path5345"
|1644| •••••••••••style="opacity:0.17700004;fill:none;fill-opacity:0.08163267;stroke:#ffffff;stroke-width:6.31511879;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter5375)"•/>
|1645| ••••••••<circle
|1646| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient5494);stroke-width:2.01202369;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"
|1647| •••••••••••id="circle5470"
|1648| •••••••••••cx="128"
|1649| •••••••••••cy="923.83844"
|1650| •••••••••••r="101.56532"•/>
|1651| ••••••••<circle
|1652| •••••••••••transform="matrix(1.0291395,0,0,1.0291395,-3.7298569,-26.920198)"
|1653| •••••••••••r="111.46481"
|1654| •••••••••••cy="923.83844"
|1655| •••••••••••cx="127.99999"
|1656| •••••••••••id="circle5496"
|1657| •••••••••••style="opacity:0.60100002;fill:none;fill-opacity:1;stroke:url(#linearGradient5538);stroke-width:1.95211279;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter5676)"•/>
|1658| ••••••••<ellipse
|1659| •••••••••••ry="101.60686"
|1660| •••••••••••rx="101.60995"
|1661| •••••••••••transform="matrix(-0.49997726,-0.86603853,0.86601227,-0.50002274,0,0)"
|1662| •••••••••••cy="-351.11252"
|1663| •••••••••••cx="-864.17487"
|1664| •••••••••••id="circle5680"
|1665| •••••••••••style="opacity:0.519;fill:none;fill-opacity:1;stroke:url(#linearGradient5682);stroke-width:2.01202369;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"•/>
|1666| ••••••••<path
|1667| •••••••••••sodipodi:nodetypes="ccccccc"
|1668| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:0.597;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:none;fill-opacity:1;fill-rule:nonzero;stroke:url(#radialGradient6175);stroke-width:2.01202369;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1669| •••••••••••d="m•156.73753,922.75301•-21.57057,-12.44982•-21.56655,-12.4498•c•-0.44291,-0.25576•-0.94347,-0.39628•-1.4548,-0.40836•-1.71267,-0.0399•-3.12238,1.33695•-3.12291,3.04959•l•0,24.89962•0,24.89761"
|1670| •••••••••••id="path6163"
|1671| •••••••••••inkscape:connector-curvature="0"•/>
|1672| ••••••••<path
|1673| •••••••••••clip-path="url(#clipPath6215)"
|1674| •••••••••••inkscape:connector-curvature="0"
|1675| •••••••••••style="opacity:0.51000001;fill:none;fill-opacity:1;stroke:#bf155b;stroke-width:2.01202369;stroke-opacity:1;filter:url(#filter6277)"
|1676| •••••••••••d="m•105.17325,806.18572•c•-3.06859,0.56361•-6.11393,1.24721•-9.129005,2.04923•-3.838255,1.06506•-7.62084,2.32142•-11.333578,3.76438•-3.712189,1.44307•-7.34989,3.07087•-10.899472,4.87732•-3.549153,1.80656•-7.005749,3.78947•-10.35684,5.94129•-3.351877,2.15253•-6.593991,4.47137•-9.714191,6.94783•-3.119992,2.47544•-6.114241,5.10535•-8.971529,7.87988•-0.367219,0.38909•-0.731819,0.78065•-1.093777,1.17464•2.60205,17.85956•16.832359,40.03752•30.863064,55.74236•-4.76734,8.84435•-7.265993,18.73329•-7.272057,28.78068•0.02104,2.87431•0.246096,5.7435•0.673482,8.58593•-20.257302,-9.18513•-43.077023,-26.53494•-52.798465,-47.36396•-0.440667,1.15171•-0.863474,2.31018•-1.268271,3.47498•-1.176789,3.80495•-2.162562,7.66637•-2.953625,11.56979•-0.79154,3.90311•-1.3874065,7.84335•-1.7853678,11.80598•-0.39733,3.96334•-0.5961891,7.94407•-0.5958321,11.92728•-4.394e-4,2.81936•0.098928,5.63785•0.2979155,8.45018•0.282275,3.97319•0.763088,7.92978•1.4406374,11.85493•0.625626,3.51826•1.408798,7.00668•2.347153,10.45473•16.778133,6.68355•43.114514,5.45001���63.748015,1.14301•6.818545,11.02763•16.987182,19.58379•29.018153,24.41667•-18.071844,12.93645•-44.490188,24.02095•-67.37308,22.03245•1.384097,1.665•2.813203,3.2921•4.285735,4.8794•2.774977,2.8571•5.691103,5.5737•8.737453,8.1395•3.046107,2.5658•6.218619,4.9777•9.505651,7.2266•3.287242,2.2488•6.684891,4.3319•10.180217,6.2413•3.495379,1.9096•7.084075,3.6433•10.752641,5.1944•3.66896,1.5509•7.413193,2.9174•11.218668,4.0942•1.438565,0.3959•2.884421,0.7648•4.336807,1.1066•14.138748,-11.1844•26.206378,-34.5828•32.780368,-54.56406•12.95816,-0.38251•25.45395,-4.90132•35.65955,-12.89544•2.15922,22.12638•-1.46693,50.5581•-14.64692,69.3832•3.06859,-0.5636•6.11393,-1.2473•9.129,-2.0493•3.83826,-1.0651•7.62084,-2.3214•11.33358,-3.7644•3.71219,-1.4431•7.34989,-3.0709•10.89947,-4.8773•3.54915,-1.8066•7.00575,-3.7895•10.35684,-5.9413•3.35188,-2.1525•6.59399,-4.4714•9.71419,-6.9478•3.11999,-2.4754•6.11424,-5.1054•8.97153,-7.8799•0.36722,-0.3891•0.73182,-0.7806•1.09378,-1.1746•-2.60204,-17.85957•-16.83236,-40.03755•-30.86307,-55.74238•4.76735,-8.84435•7.266,-18.7333•7.27207,-28.78069•-0.021,-2.8743•-0.24611,-5.74349•-0.6735,-8.58592•20.25731,9.18513•43.07704,26.53494•52.79848,47.36396•0.44067,-1.15171•0.86347,-2.31018•1.26827,-3.47499•1.17679,-3.80495•2.16256,-7.66636•2.95362,-11.56978•0.79154,-3.90311•1.38741,-7.84335•1.78537,-11.80598•0.39733,-3.96334•0.59619,-7.94408•0.59583,-11.92729•4.4e-4,-2.81936•-0.0989,-5.63784•-0.29791,-8.45017•-0.28228,-3.97319•-0.76309,-7.92978•-1.44064,-11.85493•-0.62776,-3.53416•-1.41449,-7.03823•-2.35779,-10.50154•-20.56165,-7.32804•-45.89823,-4.79548•-63.74906,-1.11372•-6.81835,-11.01918•-16.98234,-19.56874•-29.00647,-24.39915•18.07184,-12.93645•44.49019,-24.02091•67.37307,-22.03241•-1.38409,-1.66502•-2.8132,-3.2921•-4.28573,-4.87944•-2.77498,-2.85712•-5.6911,-5.57368•-8.73745,-8.13949•-3.04611,-2.56581•-6.21862,-4.97769•-9.50565,-7.22659•-3.28724,-2.24885•-6.68489,-4.3319•-10.18022,-6.24135•-3.49538,-1.90963•-7.08407,-3.64325•-10.75264,-5.19438•-3.66896,-1.55092•-7.41319,-2.91736•-11.21867,-4.09421•-1.42662,-0.39262•-2.86041,-0.75869•-4.30063,-1.09804•-14.14688,11.18369•-26.2293,34.57475•-32.8107,54.55552•-12.96018,0.38127•-25.4582,4.90015•-35.665394,12.89544•-2.15922,-22.12637•1.466931,-50.55807•14.646924,-69.38315•z"
|1677| •••••••••••id="path6211"
|1678| •••••••••••sodipodi:nodetypes="ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|1679| ••••••••<path
|1680| •••••••••••inkscape:transform-center-x="81.728128"
|1681| •••••••••••inkscape:transform-center-y="-28.22095"
|1682| •••••••••••style="opacity:0.11499999;fill:none;fill-opacity:1;stroke:#ffffff;stroke-width:6.57629967;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"
|1683| •••••••••••d="m•32.358044,901.23762•c•0.02657,-5.66368•3.585099,-18.46553•13.194775,-25.23246"
|1684| •••••••••••id="path6068"
|1685| •••••••••••inkscape:connector-curvature="0"
|1686| •••••••••••sodipodi:nodetypes="cc"•/>
|1687| ••••••••<path
|1688| •••••••••••sodipodi:nodetypes="sssss"
|1689| •••••••••••inkscape:connector-curvature="0"
|1690| •••••••••••id="path4664"
|1691| •••••••••••d="m•137.66197,820.66774•c•0,2.99924•-5.50895,0.0597•-12.3046,0.0597•-6.79565,0•-12.30461,2.93956•-12.30461,-0.0597•0,-2.99926•5.50896,-5.43063•12.30461,-5.43063•6.79565,0•12.3046,2.43137•12.3046,5.43063•z"
|1692| •••••••••••style="opacity:0.16000001;fill:#ffffff;fill-opacity:0.414966;stroke:none;stroke-width:2;stroke-opacity:1;filter:url(#filter5051)"•/>
|1693| ••••••</g>
|1694| ••••••<g
|1695| •••••••••id="g10990">
|1696| ••••••••<ellipse
|1697| •••••••••••transform="matrix(1.174163,0,0,1.8959367,-55.78659,-88.750895)"
|1698| •••••••••••ry="1.0625"
|1699| •••••••••••rx="12.9375"
|1700| •••••••••••cy="96.687508"
|1701| •••••••••••cx="320.3125"
|1702| •••••••••••id="path9902"
|1703| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:2.68092012;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986)"•/>
|1704| ••••••••<g
|1705| •••••••••••transform="matrix(2.8815724,0,0,2.8815724,-576.10652,-584.75884)"
|1706| •••••••••••id="g5243">
|1707| ••••••••••<circle
|1708| •••••••••••••r="7.4568801"
|1709| •••••••••••••cy="228.90576"
|1710| •••••••••••••cx="311"
|1711| •••••••••••••id="circle5245"
|1712| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255);fill-opacity:1;stroke:url(#linearGradient5257);stroke-width:0.34703273;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1713| ••••••••••<path
|1714| •••••••••••••inkscape:connector-curvature="0"
|1715| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261);fill-opacity:1;stroke:none;stroke-width:0.98192221;stroke-opacity:1;enable-background:new"
|1716| •••••••••••••d="m•309.6036,221.77878•c•-0.18772,0.0345•-0.37401,0.0764•-0.55846,0.12535•-0.2348,0.0651•-0.46619,0.14202•-0.69331,0.23028•-0.22708,0.0882•-0.44964,0.18786•-0.66678,0.29837•-0.21711,0.11053•-0.42857,0.23182•-0.63356,0.36346•-0.20506,0.13167•-0.40338,0.27354•-0.59426,0.42503•-0.19086,0.15144•-0.37403,0.31231•-0.54882,0.48203•-0.0225,0.0238•-0.0448,0.0478•-0.0669,0.0717•0.15918,1.09252•0.49822,2.09893•1.46702,3.18335•-0.32917,0.61068•-0.50172,1.29351•-0.50212,1.98728•10e-4,0.19845•0.017,0.39658•0.0465,0.59283•-1.39874,-0.63422•-2.16224,-1.69087•-2.75694,-2.96507•-0.027,0.0705•-0.0528,0.14134•-0.0777,0.2126•-0.0718,0.23275•-0.13229,0.46898•-0.18068,0.70775•-0.0484,0.23877•-0.0849,0.47982•-0.10922,0.72223•-0.0243,0.24245•-0.0365,0.48597•-0.0365,0.72964•-3e-5,0.17248•0.005,0.34489•0.0182,0.51693•0.0172,0.24307•0.0468,0.48511•0.088,0.72522•0.0382,0.21522•0.0863,0.42862•0.14359,0.63955•1.02639,0.40887•2.06843,0.61857•3.49315,0.32119•0.4708,0.76145•1.17295,1.35225•2.00367,1.68595•-1.24784,0.89326•-2.54358,1.02594•-3.94341,0.90428•0.0846,0.10194•0.1721,0.20141•0.26217,0.29851•0.16977,0.17477•0.34814,0.34098•0.5345,0.49793•0.18635,0.15697•0.38043,0.3045•0.5815,0.44208•0.20109,0.13757•0.40895,0.265•0.62277,0.3818•0.21383,0.11682•0.43336,0.22288•0.65778,0.31776•0.22443,0.0949•0.45351,0.17847•0.68628,0.25047•0.0879,0.0242•0.17647,0.0468•0.26531,0.0676•0.86494,-0.68421•1.56567,-1.48045•2.01957,-2.86013•0.89477,-0.0265•1.75759,-0.33844•2.46226,-0.89042•0.14911,1.5278•-0.38482,2.71663•-1.19108,3.86823•0.18772,-0.0345•0.37401,-0.0763•0.55845,-0.12536•0.23479,-0.0651•0.46619,-0.14202•0.69331,-0.23028•0.22709,-0.0882•0.44965,-0.18786•0.66678,-0.29837•0.21711,-0.11051•0.42858,-0.23182•0.63357,-0.36347•0.20505,-0.13164•0.40338,-0.27351•0.59426,-0.42501•0.19085,-0.15143•0.37403,-0.31233•0.54882,-0.48205•0.0225,-0.0239•0.0448,-0.0478•0.0669,-0.0717•-0.15918,-1.09254•-0.49822,-2.09893•-1.46701,-3.18334•0.32917,-0.61071•0.50171,-1.2935•0.50211,-1.98726•-0.001,-0.19848•-0.017,-0.39659•-0.0465,-0.59286•1.39874,0.63422•2.16223,1.69086•2.75694,2.96505•0.027,-0.0704•0.0528,-0.14132•0.0777,-0.21257•0.0718,-0.23276•0.13229,-0.469•0.18068,-0.70779•0.0484,-0.23875•0.0849,-0.47979•0.10922,-0.7222•0.0243,-0.24246•0.0364,-0.48599•0.0364,-0.72964•3e-5,-0.17249•-0.005,-0.3449•-0.0181,-0.51694•-0.0172,-0.24306•-0.0468,-0.4851•-0.088,-0.72522•-0.0384,-0.2162•-0.0865,-0.43054•-0.14424,-0.6424•-1.25785,-0.4483•-2.26072,-0.57373•-3.49331,-0.31955•-0.47081,-0.76085•-1.17261,-1.3512•-2.00286,-1.68474•1.24785,-0.89324•2.54358,-1.02596•3.94341,-0.90432•-0.0846,-0.10184•-0.17209,-0.20138•-0.26217,-0.29847•-0.16976,-0.1748•-0.34814,-0.34097•-0.5345,-0.49792•-0.18634,-0.15697•-0.38042,-0.30453•-0.5815,-0.4421•-0.20109,-0.13758•-0.40894,-0.265•-0.62277,-0.38181•-0.21382,-0.11681•-0.43335,-0.22287•-0.65777,-0.31775•-0.22444,-0.0949•-0.45352,-0.17848•-0.68629,-0.25046•-0.0872,-0.024•-0.175,-0.0465•-0.26309,-0.0672•-0.86543,0.68414•-1.56697,1.47995•-2.02141,2.85959•-0.89488,0.0264•-1.75786,0.33834•-2.46264,0.89043•-0.14911,-1.5278•0.38482,-2.71662•1.19109,-3.86823•z"
|1717| •••••••••••••id="path5249"
|1718| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|1719| ••••••••••<path
|1720| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|1721| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|1722| •••••••••••••id="path5251"
|1723| •••••••••••••inkscape:connector-curvature="0"
|1724| •••••••••••••sodipodi:nodetypes="ccccccccccc"•/>
|1725| ••••••••••<circle
|1726| •••••••••••••transform="matrix(0.98295815,0,0,0.98295815,5.3000119,3.9025811)"
|1727| •••••••••••••r="6.845387"
|1728| •••••••••••••cy="229"
|1729| •••••••••••••cx="311"
|1730| •••••••••••••id="circle5253"
|1731| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient5265);stroke-width:0.69406551;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6749);enable-background:new"•/>
|1732| ••••••••••<circle
|1733| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient6755);stroke-width:1.54915619;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6891);enable-background:new"
|1734| •••••••••••••id="circle6753"
|1735| •••••••••••••cx="311"
|1736| •••••••••••••cy="229"
|1737| •••••••••••••r="6.845387"
|1738| •••••••••••••transform="matrix(0.89605621,0,0,-0.89605621,32.326515,434.19687)"•/>
|1739| ••••••••••<circle
|1740| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient5259);stroke-width:0.34908462;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1741| •••••••••••••id="circle5247"
|1742| •••••••••••••cx="311"
|1743| •••••••••••••cy="229.00005"
|1744| •••••••••••••r="7.2057347"•/>
|1745| ••••••••••<circle
|1746| •••••••••••••r="5.5651455"
|1747| •••••••••••••cy="229.00003"
|1748| •••••••••••••cx="311"
|1749| •••••••••••••id="circle6763"
|1750| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient9898);stroke-width:0.34908459;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|1751| ••••••••••<circle
|1752| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient6765);stroke-width:0.34908459;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|1753| •••••••••••••id="circle6895"
|1754| •••••••••••••cx="311"
|1755| •••••••••••••cy="229.00003"
|1756| •••••••••••••r="5.5651455"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
data/icons/hicolor/lollypop.svg
| 165| •••••••gradientTransform="matrix(0.73504867,-0.01300132,0.00259775,0.35804546,32.195813,671.24168)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (102 > 79)
data/icons/hicolor/lollypop.svg
| 214| •••••••gradientTransform="matrix(0.76001888,0.76001888,-0.90000762,0.90000762,785.13388,23.083241)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (102 > 79)
data/icons/hicolor/lollypop.svg
| 237| •••••••gradientTransform="matrix(1.1525388,0.66541854,-0.80501768,1.3943316,699.13037,-411.99831)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/icons/hicolor/lollypop.svg
| 279| •••••••••style="opacity:1;fill:url(#radialGradient5158);fill-opacity:1;stroke:none;stroke-opacity:1"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (103 > 79)
data/icons/hicolor/lollypop.svg
| 339| •••••••gradientTransform="matrix(1.0302364,0,0,1.0299408,-3.4803214,-28.583242)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (83 > 79)
data/icons/hicolor/lollypop.svg
| 349| •••••••gradientTransform="matrix(1.5735434,0,0,1.7216413,-66.581494,-661.84942)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
| 392| •••••••••style="opacity:1;fill:url(#radialGradient5158);fill-opacity:1;stroke:none;stroke-opacity:1"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (103 > 79)
data/icons/hicolor/lollypop.svg
| 416| •••••••gradientTransform="matrix(0.9753759,0,0,0.9753759,3.9025941,798.70919)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/icons/hicolor/lollypop.svg
| 437| •••���•••••d="m•106.42383,889.60156•c•-2.2448,-0.0524•-4.09304,1.75264•-4.09375,3.99805•l•0,32.64453•0,32.64453•c•-4e-5,3.07923•3.33305,5.004•6,3.46485•l•28.26953,-16.32227•28.27148,-16.32227•c•2.66559,-1.54001•2.66559,-5.38772•0,-6.92773•l•-28.27148,-16.32227•-28.26953,-16.32226•c•-0.58054,-0.3353•-1.23603,-0.51932•-1.90625,-0.53516•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (336 > 79)
data/icons/hicolor/lollypop.svg
| 438| •••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient4692);fill-opacity:1;fill-rule:nonzero;stroke:#a7003f;stroke-width:1;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1024 > 79)
data/icons/hicolor/lollypop.svg
| 482| •••••••••style="opacity:1;fill:url(#radialGradient4568);fill-opacity:1;stroke:none;stroke-opacity:1"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/icons/hicolor/lollypop.svg
| 536| •••••••gradientTransform="matrix(0.89532561,0,0,0.89532561,13.39832,96.702213)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/icons/hicolor/lollypop.svg
| 576| •••••••gradientTransform="matrix(0.89571902,0,0,0.89569187,-978.82687,-1178.5871)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/icons/hicolor/lollypop.svg
| 590| •••••••gradientTransform="matrix(-0.99728124,1.3274369,-0.93371492,-0.70108225,1076.8672,1369.0319)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/icons/hicolor/lollypop.svg
| 596| •••••••••sodipodi:nodetypes="ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/icons/hicolor/lollypop.svg
| 598| •••••••••d="m•105.17325,806.18572•c•-3.06859,0.56361•-6.11393,1.24721•-9.129005,2.04923•-3.838255,1.06506•-7.62084,2.32142•-11.333578,3.76438•-3.712189,1.44307•-7.34989,3.07087•-10.899472,4.87732•-3.549153,1.80656•-7.005749,3.78947•-10.35684,5.94129•-3.351877,2.15253•-6.593991,4.47137•-9.714191,6.94783•-3.119992,2.47544•-6.114241,5.10535•-8.971529,7.87988•-0.367219,0.38909•-0.731819,0.78065•-1.093777,1.17464•2.60205,17.85956•16.832359,40.03752•30.863064,55.74236•-4.76734,8.84435•-7.265993,18.73329•-7.272057,28.78068•0.02104,2.87431•0.246096,5.7435•0.673482,8.58593•-20.257302,-9.18513•-43.077023,-26.53494•-52.798465,-47.36396•-0.440667,1.15171•-0.863474,2.31018•-1.268271,3.47498•-1.176789,3.80495•-2.162562,7.66637•-2.953625,11.56979•-0.79154,3.90311•-1.3874065,7.84335•-1.7853678,11.80598•-0.39733,3.96334•-0.5961891,7.94407•-0.5958321,11.92728•-4.394e-4,2.81936•0.098928,5.63785•0.2979155,8.45018•0.282275,3.97319•0.763088,7.92978•1.4406374,11.85493•0.625626,3.51826•1.408798,7.00668•2.347153,10.45473•16.778133,6.68355•43.114514,5.45001•63.748015,1.14301•6.818545,11.02763•16.987182,19.58379•29.018153,24.41667•-18.071844,12.93645•-44.490188,24.02095•-67.37308,22.03245•1.384097,1.665•2.813203,3.2921•4.285735,4.8794•2.774977,2.8571•5.691103,5.5737•8.737453,8.1395•3.046107,2.5658•6.218619,4.9777•9.505651,7.2266•3.287242,2.2488•6.684891,4.3319•10.180217,6.2413•3.495379,1.9096•7.084075,3.6433•10.752641,5.1944•3.66896,1.5509•7.413193,2.9174•11.218668,4.0942•1.438565,0.3959•2.884421,0.7648•4.336807,1.1066•14.138748,-11.1844•26.206378,-34.5828•32.780368,-54.56406•12.95816,-0.38251•25.45395,-4.90132•35.65955,-12.89544•2.15922,22.12638•-1.46693,50.5581•-14.64692,69.3832•3.06859,-0.5636•6.11393,-1.2473•9.129,-2.0493•3.83826,-1.0651•7.62084,-2.3214•11.33358,-3.7644•3.71219,-1.4431•7.34989,-3.0709•10.89947,-4.8773•3.54915,-1.8066•7.00575,-3.7895•10.35684,-5.9413•3.35188,-2.1525•6.59399,-4.4714•9.71419,-6.9478•3.11999,-2.4754•6.11424,-5.1054•8.97153,-7.8799•0.36722,-0.3891•0.73182,-0.7806•1.09378,-1.1746•-2.60204,-17.85957•-16.83236,-40.03755•-30.86307,-55.74238•4.76735,-8.84435•7.266,-18.7333•7.27207,-28.78069•-0.021,-2.8743•-0.24611,-5.74349•-0.6735,-8.58592•20.25731,9.18513•43.07704,26.53494•52.79848,47.36396•0.44067,-1.15171•0.86347,-2.31018•1.26827,-3.47499•1.17679,-3.80495•2.16256,-7.66636•2.95362,-11.56978•0.79154,-3.90311•1.38741,-7.84335•1.78537,-11.80598•0.39733,-3.96334•0.59619,-7.94408•0.59583,-11.92729•4.4e-4,-2.81936•-0.0989,-5.63784•-0.29791,-8.45017•-0.28228,-3.97319•-0.76309,-7.92978•-1.44064,-11.85493•-0.62776,-3.53416•-1.41449,-7.03823•-2.35779,-10.50154•-20.56165,-7.32804•-45.89823,-4.79548•-63.74906,-1.11372•-6.81835,-11.01918•-16.98234,-19.56874•-29.00647,-24.39915•18.07184,-12.93645•44.49019,-24.02091•67.37307,-22.03241•-1.38409,-1.66502•-2.8132,-3.2921•-4.28573,-4.87944•-2.77498,-2.85712•-5.6911,-5.57368•-8.73745,-8.13949•-3.04611,-2.56581•-6.21862,-4.97769•-9.50565,-7.22659•-3.28724,-2.24885•-6.68489,-4.3319•-10.18022,-6.24135•-3.49538,-1.90963•-7.08407,-3.64325•-10.75264,-5.19438•-3.66896,-1.55092•-7.41319,-2.91736•-11.21867,-4.09421•-1.42662,-0.39262•-2.86041,-0.75869•-4.30063,-1.09804•-14.14688,11.18369•-26.2293,34.57475•-32.8107,54.55552•-12.96018,0.38127•-25.4582,4.90015•-35.665394,12.89544•-2.15922,-22.12637•1.466931,-50.55807•14.646924,-69.38315•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3320 > 79)
data/icons/hicolor/lollypop.svg
| 599| •••••••••style="opacity:1;fill:url(#radialGradient6219);fill-opacity:1;stroke:none;stroke-opacity:1"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (100 > 79)
data/icons/hicolor/lollypop.svg
| 654| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
| 664| •••••••gradientTransform="matrix(0.07050551,0.04070639,-0.04924624,0.08529698,345.93839,147.25747)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/icons/hicolor/lollypop.svg
| 675| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
| 799| •••••••gradientTransform="matrix(0.07050551,0.04070639,-0.04924624,0.08529698,345.93839,147.25747)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/icons/hicolor/lollypop.svg
| 810| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
| 867| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
| 931| •••••••gradientTransform="matrix(0.07050551,0.04070639,-0.04924624,0.08529698,345.93839,147.25747)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/icons/hicolor/lollypop.svg
| 942| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
| 999| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
|1053| •••••••gradientTransform="matrix(0.07004457,0.04044027,-0.04892429,0.08473934,345.70997,147.79151)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (99 > 79)
data/icons/hicolor/lollypop.svg
|1064| •••••••gradientTransform="matrix(0.10281937,0,0,0.11249646,298.05063,125.28526)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
|1075| •••••••gradientTransform="matrix(1.1153624,0,0,1.1153624,-35.877603,-26.417915)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
|1115| •••••••gradientTransform="matrix(0.81155772,0,0,0.81173545,58.605544,-414.88742)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/icons/hicolor/lollypop.svg
|1125| •••••••gradientTransform="matrix(1.0570649,0,0,1.0570847,-17.747078,-13.072327)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (80 > 79)
data/icons/hicolor/lollypop.svg
|1228| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#eeeeec;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (181 > 79)
data/icons/hicolor/lollypop.svg
|1244| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#eeeeec;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (181 > 79)
data/icons/hicolor/lollypop.svg
|1254| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#ffffff;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (184 > 79)
data/icons/hicolor/lollypop.svg
|1262| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#fffbf1;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (184 > 79)
data/icons/hicolor/lollypop.svg
|1266| •••••••••style="font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:18px;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans';display:inline;fill:#000000;fill-opacity:1;stroke:none;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (254 > 79)
data/icons/hicolor/lollypop.svg
|1274| •••••••••••style="font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans'">Apps</tspan></text>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (184 > 79)
data/icons/hicolor/lollypop.svg
|1279| •••••••••style="font-style:normal;font-variant:normal;font-weight:bold;font-stretch:normal;font-size:18px;line-height:125%;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans•Bold';text-align:start;writing-mode:lr-tb;text-anchor:start;display:inline;fill:#000000;fill-opacity:1;stroke:none;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (328 > 79)
data/icons/hicolor/lollypop.svg
|1287| •••••••••••style="font-style:normal;font-variant:normal;font-weight:bold;font-stretch:normal;font-size:18px;font-family:'DejaVu•Sans';-inkscape-font-specification:'DejaVu•Sans•Bold'">Lollypop</tspan></text>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (206 > 79)
data/icons/hicolor/lollypop.svg
|1295| •••••••••style="display:inline;overflow:visible;visibility:visible;fill:#eeeeec;fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:2;marker:none;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (181 > 79)
data/icons/hicolor/lollypop.svg
|1309| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:4.02376175;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986-3)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (233 > 79)
data/icons/hicolor/lollypop.svg
|1319| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255-8);fill-opacity:1;stroke:url(#linearGradient5257-2);stroke-width:0.52085739;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (277 > 79)
data/icons/hicolor/lollypop.svg
|1322| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261-4);fill-opacity:1;stroke:none;stroke-width:1.47375572;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (167 > 79)
data/icons/hicolor/lollypop.svg
|1323| •••••••••••••d="m•309.6036,221.77878•c•-0.18772,0.0345•-0.37401,0.0764•-0.55846,0.12535•-0.2348,0.0651•-0.46619,0.14202•-0.69331,0.23028•-0.22708,0.0882•-0.44964,0.18786•-0.66678,0.29837•-0.21711,0.11053•-0.42857,0.23182•-0.63356,0.36346•-0.20506,0.13167•-0.40338,0.27354•-0.59426,0.42503•-0.19086,0.15144•-0.37403,0.31231•-0.54882,0.48203•-0.0225,0.0238•-0.0448,0.0478•-0.0669,0.0717•0.15918,1.09252•0.49822,2.09893•1.46702,3.18335•-0.32917,0.61068•-0.50172,1.29351•-0.50212,1.98728•10e-4,0.19845•0.017,0.39658•0.0465,0.59283•-1.39874,-0.63422•-2.16224,-1.69087•-2.75694,-2.96507•-0.027,0.0705•-0.0528,0.14134•-0.0777,0.2126•-0.0718,0.23275•-0.13229,0.46898•-0.18068,0.70775•-0.0484,0.23877•-0.0849,0.47982•-0.10922,0.72223•-0.0243,0.24245•-0.0365,0.48597•-0.0365,0.72964•-3e-5,0.17248•0.005,0.34489•0.0182,0.51693•0.0172,0.24307•0.0468,0.48511•0.088,0.72522•0.0382,0.21522•0.0863,0.42862•0.14359,0.63955•1.02639,0.40887•2.06843,0.61857•3.49315,0.32119•0.4708,0.76145•1.17295,1.35225•2.00367,1.68595•-1.24784,0.89326•-2.54358,1.02594•-3.94341,0.90428•0.0846,0.10194•0.1721,0.20141•0.26217,0.29851•0.16977,0.17477•0.34814,0.34098•0.5345,0.49793•0.18635,0.15697•0.38043,0.3045•0.5815,0.44208•0.20109,0.13757•0.40895,0.265•0.62277,0.3818•0.21383,0.11682•0.43336,0.22288•0.65778,0.31776•0.22443,0.0949•0.45351,0.17847•0.68628,0.25047•0.0879,0.0242•0.17647,0.0468•0.26531,0.0676•0.86494,-0.68421•1.56567,-1.48045•2.01957,-2.86013•0.89477,-0.0265•1.75759,-0.33844•2.46226,-0.89042•0.14911,1.5278•-0.38482,2.71663•-1.19108,3.86823•0.18772,-0.0345•0.37401,-0.0763•0.55845,-0.12536•0.23479,-0.0651•0.46619,-0.14202•0.69331,-0.23028•0.22709,-0.0882•0.44965,-0.18786•0.66678,-0.29837•0.21711,-0.11051•0.42858,-0.23182•0.63357,-0.36347•0.20505,-0.13164•0.40338,-0.27351•0.59426,-0.42501•0.19085,-0.15143•0.37403,-0.31233•0.54882,-0.48205•0.0225,-0.0239•0.0448,-0.0478•0.0669,-0.0717•-0.15918,-1.09254•-0.49822,-2.09893•-1.46701,-3.18334•0.32917,-0.61071•0.50171,-1.2935•0.50211,-1.98726•-0.001,-0.19848•-0.017,-0.39659•-0.0465,-0.59286•1.39874,0.63422•2.16223,1.69086•2.75694,2.96505•0.027,-0.0704•0.0528,-0.14132•0.0777,-0.21257•0.0718,-0.23276•0.13229,-0.469•0.18068,-0.70779•0.0484,-0.23875•0.0849,-0.47979•0.10922,-0.7222•0.0243,-0.24246•0.0364,-0.48599•0.0364,-0.72964•3e-5,-0.17249•-0.005,-0.3449•-0.0181,-0.51694•-0.0172,-0.24306•-0.0468,-0.4851•-0.088,-0.72522•-0.0384,-0.2162•-0.0865,-0.43054•-0.14424,-0.6424•-1.25785,-0.4483•-2.26072,-0.57373•-3.49331,-0.31955•-0.47081,-0.76085•-1.17261,-1.3512•-2.00286,-1.68474•1.24785,-0.89324•2.54358,-1.02596•3.94341,-0.90432•-0.0846,-0.10184•-0.17209,-0.20138•-0.26217,-0.29847•-0.16976,-0.1748•-0.34814,-0.34097•-0.5345,-0.49792•-0.18634,-0.15697•-0.38042,-0.30453•-0.5815,-0.4421•-0.20109,-0.13758•-0.40894,-0.265•-0.62277,-0.38181•-0.21382,-0.11681•-0.43335,-0.22287•-0.65777,-0.31775•-0.22444,-0.0949•-0.45352,-0.17848•-0.68629,-0.25046•-0.0872,-0.024•-0.175,-0.0465•-0.26309,-0.0672•-0.86543,0.68414•-1.56697,1.47995•-2.02141,2.85959•-0.89488,0.0264•-1.75786,0.33834•-2.46264,0.89043•-0.14911,-1.5278•0.38482,-2.71662•1.19109,-3.86823•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3082 > 79)
data/icons/hicolor/lollypop.svg
|1325| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/icons/hicolor/lollypop.svg
|1327| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263-5);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1.50088847;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1033 > 79)
data/icons/hicolor/lollypop.svg
|1328| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035���-0.12833,-0.0361•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (329 > 79)
data/icons/hicolor/lollypop.svg
|1338| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient5265-6);stroke-width:1.04171491;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6749-6);enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (285 > 79)
data/icons/hicolor/lollypop.svg
|1340| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient6755-0);stroke-width:2.32511067;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6891-2);enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (280 > 79)
data/icons/hicolor/lollypop.svg
|1345| •••••••••••••transform="matrix(0.89605621,0,0,-0.89605621,32.326515,434.19687)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/icons/hicolor/lollypop.svg
|1347| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient5259-7);stroke-width:0.52393711;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (260 > 79)
|1357| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient9898-7);stroke-width:0.52393705;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (264 > 79)
data/icons/hicolor/lollypop.svg
|1359| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient6765-3);stroke-width:0.52393705;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (261 > 79)
data/icons/hicolor/lollypop.svg
|1377| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:5.34782887;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986-3-6)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (235 > 79)
data/icons/hicolor/lollypop.svg
|1387| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255-8-1);fill-opacity:1;stroke:url(#linearGradient5257-2-9);stroke-width:0.69225174;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (281 > 79)
data/icons/hicolor/lollypop.svg
|1390| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261-4-1);fill-opacity:1;stroke:none;stroke-width:1.9587127;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (168 > 79)
data/icons/hicolor/lollypop.svg
|1391| •••••••••••••d="m•309.6036,221.77878•c•-0.18772,0.0345•-0.37401,0.0764•-0.55846,0.12535•-0.2348,0.0651•-0.46619,0.14202•-0.69331,0.23028•-0.22708,0.0882•-0.44964,0.18786•-0.66678,0.29837•-0.21711,0.11053•-0.42857,0.23182•-0.63356,0.36346•-0.20506,0.13167•-0.40338,0.27354•-0.59426,0.42503•-0.19086,0.15144•-0.37403,0.31231•-0.54882,0.48203•-0.0225,0.0238•-0.0448,0.0478•-0.0669,0.0717•0.15918,1.09252•0.49822,2.09893•1.46702,3.18335•-0.32917,0.61068•-0.50172,1.29351•-0.50212,1.98728•10e-4,0.19845•0.017,0.39658•0.0465,0.59283•-1.39874,-0.63422•-2.16224,-1.69087•-2.75694,-2.96507•-0.027,0.0705•-0.0528,0.14134•-0.0777,0.2126•-0.0718,0.23275•-0.13229,0.46898•-0.18068,0.70775•-0.0484,0.23877•-0.0849,0.47982•-0.10922,0.72223•-0.0243,0.24245•-0.0365,0.48597•-0.0365,0.72964•-3e-5,0.17248•0.005,0.34489•0.0182,0.51693•0.0172,0.24307•0.0468,0.48511•0.088,0.72522•0.0382,0.21522•0.0863,0.42862•0.14359,0.63955•1.02639,0.40887•2.06843,0.61857•3.49315,0.32119•0.4708,0.76145•1.17295,1.35225•2.00367,1.68595•-1.24784,0.89326•-2.54358,1.02594•-3.94341,0.90428•0.0846,0.10194•0.1721,0.20141•0.26217,0.29851•0.16977,0.17477•0.34814,0.34098•0.5345,0.49793•0.18635,0.15697���0.38043,0.3045•0.5815,0.44208•0.20109,0.13757•0.40895,0.265•0.62277,0.3818•0.21383,0.11682•0.43336,0.22288•0.65778,0.31776•0.22443,0.0949•0.45351,0.17847•0.68628,0.25047•0.0879,0.0242•0.17647,0.0468•0.26531,0.0676•0.86494,-0.68421•1.56567,-1.48045•2.01957,-2.86013•0.89477,-0.0265•1.75759,-0.33844•2.46226,-0.89042•0.14911,1.5278•-0.38482,2.71663•-1.19108,3.86823•0.18772,-0.0345•0.37401,-0.0763•0.55845,-0.12536•0.23479,-0.0651•0.46619,-0.14202•0.69331,-0.23028•0.22709,-0.0882•0.44965,-0.18786•0.66678,-0.29837•0.21711,-0.11051•0.42858,-0.23182•0.63357,-0.36347•0.20505,-0.13164•0.40338,-0.27351•0.59426,-0.42501•0.19085,-0.15143•0.37403,-0.31233•0.54882,-0.48205•0.0225,-0.0239•0.0448,-0.0478•0.0669,-0.0717•-0.15918,-1.09254•-0.49822,-2.09893•-1.46701,-3.18334•0.32917,-0.61071•0.50171,-1.2935•0.50211,-1.98726•-0.001,-0.19848•-0.017,-0.39659•-0.0465,-0.59286•1.39874,0.63422•2.16223,1.69086•2.75694,2.96505•0.027,-0.0704•0.0528,-0.14132•0.0777,-0.21257•0.0718,-0.23276•0.13229,-0.469•0.18068,-0.70779•0.0484,-0.23875•0.0849,-0.47979•0.10922,-0.7222•0.0243,-0.24246•0.0364,-0.48599•0.0364,-0.72964•3e-5,-0.17249•-0.005,-0.3449•-0.0181,-0.51694•-0.0172,-0.24306•-0.0468,-0.4851•-0.088,-0.72522•-0.0384,-0.2162•-0.0865,-0.43054•-0.14424,-0.6424•-1.25785,-0.4483•-2.26072,-0.57373•-3.49331,-0.31955•-0.47081,-0.76085•-1.17261,-1.3512•-2.00286,-1.68474•1.24785,-0.89324•2.54358,-1.02596•3.94341,-0.90432•-0.0846,-0.10184•-0.17209,-0.20138•-0.26217,-0.29847•-0.16976,-0.1748���-0.34814,-0.34097•-0.5345,-0.49792•-0.18634,-0.15697•-0.38042,-0.30453•-0.5815,-0.4421•-0.20109,-0.13758•-0.40894,-0.265•-0.62277,-0.38181•-0.21382,-0.11681•-0.43335,-0.22287•-0.65777,-0.31775•-0.22444,-0.0949•-0.45352,-0.17848•-0.68629,-0.25046•-0.0872,-0.024•-0.175,-0.0465•-0.26309,-0.0672•-0.86543,0.68414•-1.56697,1.47995•-2.02141,2.85959•-0.89488,0.0264•-1.75786,0.33834•-2.46264,0.89043•-0.14911,-1.5278•0.38482,-2.71662•1.19109,-3.86823•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3082 > 79)
data/icons/hicolor/lollypop.svg
|1393| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/icons/hicolor/lollypop.svg
|1395| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263-5-0);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1.99477386;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1035 > 79)
data/icons/hicolor/lollypop.svg
|1396| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (329 > 79)
data/icons/hicolor/lollypop.svg
|1406| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient5265-6-9);stroke-width:1.38450372;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6749-6-9);enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (289 > 79)
data/icons/hicolor/lollypop.svg
|1408| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient6755-0-1);stroke-width:3.09021616;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6891-2-2);enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (284 > 79)
data/icons/hicolor/lollypop.svg
|1413| •••••••••••••transform="matrix(0.89605621,0,0,-0.89605621,32.326515,434.19687)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/icons/hicolor/lollypop.svg
|1415| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient5259-7-0);stroke-width:0.69634491;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (262 > 79)
data/icons/hicolor/lollypop.svg
|1425| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient9898-7-7);stroke-width:0.69634479;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (266 > 79)
data/icons/hicolor/lollypop.svg
|1427| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient6765-3-8);stroke-width:0.69634479;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (263 > 79)
data/icons/hicolor/lollypop.svg
|1445| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:8.20918465;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986-3-6-9)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (237 > 79)
data/icons/hicolor/lollypop.svg
|1455| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255-8-1-5);fill-opacity:1;stroke:url(#linearGradient4090);stroke-width:1.06264102;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (279 > 79)
data/icons/hicolor/lollypop.svg
|1458| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261-4-1-6);fill-opacity:1;stroke:none;stroke-width:3.00672197;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (171 > 79)
data/icons/hicolor/lollypop.svg
|1459| •••••••••••••d="m•309.61273,221.82563•c•-0.1865,0.0343•-0.37157,0.0759•-0.55481,0.12453•-0.23327,0.0647•-0.46314,0.14109•-0.68878,0.22878•-0.2256,0.0876•-0.4467,0.18663•-0.66242,0.29642•-0.21569,0.1098•-0.42577,0.2303•-0.62942,0.36108•-0.20372,0.13081•-0.40074,0.27175•-0.59037,0.42225•-0.18962,0.15045•-0.37159,0.31027•-0.54524,0.47888•-0.0224,0.0237•-0.0445,0.0475•-0.0665,0.0712•0.15814,1.08538•0.49496,2.08521•1.45743,3.16254•-0.32702,0.60669•-0.49844,1.28505•-0.49884,1.97429•0.001,0.19715•0.0169,0.39399•0.0462,0.58895•-1.3896,-0.63007•-2.1481,-1.67981•-2.73892,-2.94568•-0.0268,0.07•-0.0525,0.14041•-0.0772,0.21121•-0.0713,0.23123•-0.13142,0.46591•-0.1795,0.70312•-0.0481,0.23721•-0.0843,0.47668•-0.1085,0.71751•-0.0241,0.24086•-0.0363,0.48279•-0.0363,0.72487•-3e-5,0.17135•0.005,0.34263•0.0181,0.51355•0.0171,0.24148•0.0465,0.48194•0.0874,0.72048•0.038,0.21381•0.0857,0.42582•0.14265,0.63537•1.01968,0.40619•2.05491,0.61452•3.47032,0.31909•0.46772,0.75647•1.16528,1.34341•1.99057,1.67493•-1.23969,0.88742•-2.52696,1.01923•-3.91763,0.89836•0.084,0.10128•0.17097,0.2001•0.26045,0.29656•0.16866,0.17363•0.34587,0.33875•0.53101,0.49468•0.18513,0.15594•0.37794,0.30251•0.5777,0.43919•0.19977,0.13667•0.40627,0.26326•0.6187,0.3793•0.21243,0.11606•0.43052,0.22142•0.65347,0.31568•0.22297,0.0943•0.45055,0.17731•0.6818,0.24884•0.0873,0.024•0.17531,0.0465•0.26357,0.0671•0.85929,-0.67973•1.55544,-1.47077•2.00637,-2.84143•0.88892,-0.0263•1.7461,-0.33623•2.44616,-0.8846•0.14814,1.51781•-0.3823,2.69887•-1.18329,3.84294•0.18649,-0.0343•0.37156,-0.0758•0.5548,-0.12454•0.23325,-0.0647•0.46314,-0.14109•0.68878,-0.22877•0.2256,-0.0876•0.44671,-0.18663•0.66242,-0.29642•0.21569,-0.10979•0.42578,-0.2303•0.62943,-0.36109•0.2037,-0.13078•0.40074,-0.27173•0.59037,-0.42224•0.1896,-0.15044•0.37158,-0.31028•0.54523,-0.47889•0.0224,-0.0238•0.0445,-0.0475•0.0665,-0.0712•-0.15813,-1.08539•-0.49496,-2.0852•-1.45741,-3.16252•0.32701,-0.60672•0.49843,-1.28505•0.49882,-1.97427•-9.9e-4,-0.19718•-0.0169,-0.394•-0.0462,-0.58899•1.38959,0.63008•2.14809,1.67981•2.73891,2.94567•0.0268,-0.0699•0.0525,-0.1404•0.0772,-0.21118•0.0713,-0.23124•0.13142,-0.46593•0.17949,-0.70316•0.0481,-0.23719•0.0843,-0.47666•0.10851,-0.71748•0.0241,-0.24088•0.0362,-0.48281•0.0362,-0.72487•3e-5,-0.17136•-0.005,-0.34265•-0.018,-0.51356•-0.0171,-0.24147•-0.0465,-0.48193•-0.0874,-0.72048•-0.0382,-0.21479•-0.0859,-0.42773•-0.1433,-0.6382•-1.24963,-0.44537•-2.24594,-0.56998•-3.47047,-0.31746•-0.46774,-0.75588•-1.16495,-1.34237•-1.98977,-1.67373•1.23969,-0.8874•2.52695,-1.01925•3.91763,-0.89841•-0.084,-0.10117•-0.17097,-0.20006•-0.26046,-0.29651•-0.16865,-0.17366•-0.34586,-0.33875•-0.531,-0.49467•-0.18512,-0.15594•-0.37793,-0.30254•-0.5777,-0.43921•-0.19978,-0.13668•-0.40627,-0.26327•-0.6187,-0.37931•-0.21242,-0.11605•-0.43052,-0.22142•-0.65347,-0.31568•-0.22297,-0.0943•-0.45055,-0.17731•-0.6818,-0.24882•-0.0866,-0.0238•-0.17386,-0.0462•-0.26137,-0.0668•-0.85977,0.67967•-1.55673,1.47028•-2.0082,2.8409•-0.88903,0.0262•-1.74636,0.33612•-2.44654,0.8846•-0.14813,-1.51781•0.38231,-2.69885•1.18331,-3.84294•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3077 > 79)
data/icons/hicolor/lollypop.svg
|1461| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/icons/hicolor/lollypop.svg
|1463| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263-5-0-6);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:3.06207776;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1037 > 79)
data/icons/hicolor/lollypop.svg
|1464| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (329 > 79)
data/icons/hicolor/lollypop.svg
|1474| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient4092);stroke-width:2.12528253;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new;filter:url(#filter5117)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (281 > 79)
data/icons/hicolor/lollypop.svg
|1476| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient4094);stroke-width:4.25056505;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (252 > 79)
data/icons/hicolor/lollypop.svg
|1484| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient4096);stroke-width:1.06892431;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new;filter:url(#filter5085)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (282 > 79)
data/icons/hicolor/lollypop.svg
|1494| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient4098);stroke-width:0.53132063;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (259 > 79)
data/icons/hicolor/lollypop.svg
|1529| •••••••••••style="opacity:1;fill:url(#radialGradient5912);fill-opacity:1;stroke:none;stroke-opacity:1;filter:url(#filter6207)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (126 > 79)
data/icons/hicolor/lollypop.svg
|1536| •••••••••••style="opacity:0.5473251;fill:#000000;fill-opacity:0.22448982;stroke:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.90476194;filter:url(#filter5012)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (235 > 79)
data/icons/hicolor/lollypop.svg
|1549| •••••••••••style="opacity:0.5473251;fill:#000000;fill-opacity:0.57823127;stroke:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.90476194;filter:url(#filter5012)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (238 > 79)
data/icons/hicolor/lollypop.svg
|1552| •••••••••••style="opacity:0.66300001;fill:#ff3980;fill-opacity:1;stroke:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0.90476194;filter:url(#filter5012)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (227 > 79)
data/icons/hicolor/lollypop.svg
|1563| •••••••••••style="opacity:1;fill:url(#radialGradient5136);fill-opacity:1;stroke:none;stroke-width:1.00148869;stroke-opacity:1"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (129 > 79)
data/icons/hicolor/lollypop.svg
|1565| •••••••••••sodipodi:nodetypes="ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (95 > 79)
data/icons/hicolor/lollypop.svg
|1567| •••••••••••d="m•105.17325,806.18572•c•-3.06859,0.56361•-6.11393,1.24721•-9.129005,2.04923•-3.838255,1.06506•-7.62084,2.32142•-11.333578,3.76438•-3.712189,1.44307•-7.34989,3.07087•-10.899472,4.87732•-3.549153,1.80656•-7.005749,3.78947•-10.35684,5.94129•-3.351877,2.15253•-6.593991,4.47137•-9.714191,6.94783•-3.119992,2.47544•-6.114241,5.10535•-8.971529,7.87988•-0.367219,0.38909•-0.731819,0.78065•-1.093777,1.17464•2.60205,17.85956•16.832359,40.03752•30.863064,55.74236•-4.76734,8.84435•-7.265993,18.73329•-7.272057,28.78068•0.02104,2.87431•0.246096,5.7435•0.673482,8.58593•-20.257302,-9.18513•-43.077023,-26.53494•-52.798465,-47.36396•-0.440667,1.15171•-0.863474,2.31018•-1.268271,3.47498•-1.176789,3.80495•-2.162562,7.66637•-2.953625,11.56979•-0.79154,3.90311•-1.3874065,7.84335•-1.7853678,11.80598•-0.39733,3.96334•-0.5961891,7.94407•-0.5958321,11.92728•-4.394e-4,2.81936•0.098928,5.63785•0.2979155,8.45018•0.282275,3.97319•0.763088,7.92978•1.4406374,11.85493•0.625626,3.51826•1.408798,7.00668•2.347153,10.45473•16.778133,6.68355•43.114514,5.45001•63.748015,1.14301•6.818545,11.02763•16.987182,19.58379•29.018153,24.41667•-18.071844,12.93645•-44.490188,24.02095•-67.37308,22.03245•1.384097,1.665•2.813203,3.2921•4.285735,4.8794•2.774977,2.8571•5.691103,5.5737•8.737453,8.1395•3.046107,2.5658•6.218619,4.9777•9.505651,7.2266•3.287242,2.2488•6.684891,4.3319•10.180217,6.2413•3.495379,1.9096•7.084075,3.6433•10.752641,5.1944•3.66896,1.5509•7.413193,2.9174•11.218668,4.0942•1.438565,0.3959•2.884421,0.7648•4.336807,1.1066•14.138748,-11.1844•26.206378,-34.5828•32.780368,-54.56406•12.95816,-0.38251•25.45395,-4.90132•35.65955,-12.89544•2.15922,22.12638•-1.46693,50.5581•-14.64692,69.3832•3.06859,-0.5636•6.11393,-1.2473•9.129,-2.0493•3.83826,-1.0651•7.62084,-2.3214•11.33358,-3.7644•3.71219,-1.4431•7.34989,-3.0709•10.89947,-4.8773•3.54915,-1.8066•7.00575,-3.7895•10.35684,-5.9413•3.35188,-2.1525•6.59399,-4.4714•9.71419,-6.9478•3.11999,-2.4754•6.11424,-5.1054•8.97153,-7.8799•0.36722,-0.3891•0.73182,-0.7806•1.09378,-1.1746•-2.60204,-17.85957•-16.83236,-40.03755•-30.86307,-55.74238•4.76735,-8.84435•7.266,-18.7333•7.27207,-28.78069•-0.021,-2.8743•-0.24611,-5.74349•-0.6735,-8.58592•20.25731,9.18513•43.07704,26.53494•52.79848,47.36396•0.44067,-1.15171•0.86347,-2.31018•1.26827,-3.47499•1.17679,-3.80495•2.16256,-7.66636•2.95362,-11.56978•0.79154,-3.90311•1.38741,-7.84335•1.78537,-11.80598•0.39733,-3.96334•0.59619,-7.94408•0.59583,-11.92729•4.4e-4,-2.81936•-0.0989,-5.63784•-0.29791,-8.45017•-0.28228,-3.97319•-0.76309,-7.92978•-1.44064,-11.85493•-0.62776,-3.53416•-1.41449,-7.03823•-2.35779,-10.50154•-20.56165,-7.32804•-45.89823,-4.79548•-63.74906,-1.11372•-6.81835,-11.01918•-16.98234,-19.56874•-29.00647,-24.39915•18.07184,-12.93645•44.49019,-24.02091•67.37307,-22.03241•-1.38409,-1.66502•-2.8132,-3.2921•-4.28573,-4.87944•-2.77498,-2.85712•-5.6911,-5.57368•-8.73745,-8.13949•-3.04611,-2.56581•-6.21862,-4.97769•-9.50565,-7.22659•-3.28724,-2.24885•-6.68489,-4.3319•-10.18022,-6.24135•-3.49538,-1.90963•-7.08407,-3.64325•-10.75264,-5.19438•-3.66896,-1.55092•-7.41319,-2.91736•-11.21867,-4.09421•-1.42662,-0.39262•-2.86041,-0.75869•-4.30063,-1.09804•-14.14688,11.18369•-26.2293,34.57475•-32.8107,54.55552•-12.96018,0.38127•-25.4582,4.90015•-35.665394,12.89544•-2.15922,-22.12637•1.466931,-50.55807•14.646924,-69.38315•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3322 > 79)
data/icons/hicolor/lollypop.svg
|1568| •••••••••••style="opacity:1;fill:url(#radialGradient5450);fill-opacity:1;stroke:none;stroke-opacity:1"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (102 > 79)
data/icons/hicolor/lollypop.svg
|1575| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient5442);stroke-width:16.0961895;stroke-opacity:1;filter:url(#filter5432)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (150 > 79)
data/icons/hicolor/lollypop.svg
|1584| •••••••••••d="M•43.448242,924.36218•C•43.448241,877.66553•81.303353,839.81042•128,839.81042•c•46.69665,0•84.55176,37.85511•84.55176,84.55176"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (141 > 79)
data/icons/hicolor/lollypop.svg
|1585| •••••••••••style="opacity:0.61299995;fill:none;fill-opacity:1;stroke:url(#radialGradient6007);stroke-width:7.48460388;stroke-linecap:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter5759)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (225 > 79)
data/icons/hicolor/lollypop.svg
|1587| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:none;fill-opacity:1;fill-rule:nonzero;stroke:url(#linearGradient6198);stroke-width:3.01803589;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1029 > 79)
data/icons/hicolor/lollypop.svg
|1588| •••••••••••d="m•106.16138,887.65367•c•-2.31266,-0.054•-4.2168,1.80513•-4.21754,4.11776•l•0,33.62193•0,33.62192•c•-3e-5,3.17143•3.43384,5.15384•6.18143,3.56859•l•29.1243,-16.81096•29.12631,-16.81097•c•2.74619,-1.58612•2.74619,-5.54903•0,-7.13515•l•-29.12631,-16.81096•-29.1243,-16.81097•c•-0.5981,-0.34534•-1.2734,-0.53488•-1.96389,-0.55119•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (342 > 79)
data/icons/hicolor/lollypop.svg
|1596| •••••••••••d="m•106.16138,887.65367•c•-2.31266,-0.054•-4.2168,1.80513•-4.21754,4.11776•l•0,33.62193•0,33.62192•c•-3e-5,3.17143•3.43384,5.15384•6.18143,3.56859•l•29.1243,-16.81096•29.12631,-16.81097•c•2.74619,-1.58612•2.74619,-5.54903•0,-7.13515•l•-29.12631,-16.81096•-29.1243,-16.81097•c•-0.5981,-0.34534•-1.2734,-0.53488•-1.96389,-0.55119•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (342 > 79)
data/icons/hicolor/lollypop.svg
|1597| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient6208);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1023 > 79)
data/icons/hicolor/lollypop.svg
|1602| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient6064);stroke-width:3.01803565;stroke-opacity:0.35606061;filter:url(#filter6054)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (159 > 79)
data/icons/hicolor/lollypop.svg
|1611| •••••••••••d="m•113.3714,898.92525•c•-1.62147,-0.0378•-2.95611,1.26612•-2.95662,2.88803•l•0,23.58047•0,23.57857•c•-2e-5,1.57211•1.20532,2.70773•2.59084,2.85755•l•0,-18.63312•0,-23.58047•c•5.1e-4,-1.62191•1.33514,-2.92587•2.95661,-2.88803•0.48411,0.0114•0.95801,0.14454•1.37734,0.38673•l•20.42004,11.79023•16.6995,9.64136•1.12967,-0.65151•c•1.92541,-1.11238•1.92541,-3.89023•0,-5.00261•l•-20.42193,-11.79024���-20.41812,-11.79023•c•-0.41933,-0.24221•-0.89323,-0.37529•-1.37733,-0.38673•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (485 > 79)
data/icons/hicolor/lollypop.svg
|1612| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:0.403;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#linearGradient4812);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:0.74055547;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;filter:url(#filter4983);color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1060 > 79)
data/icons/hicolor/lollypop.svg
|1616| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:0.181;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:none;fill-opacity:1;fill-rule:nonzero;stroke:#830131;stroke-width:3.9065063;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;filter:url(#filter4786);color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1039 > 79)
data/icons/hicolor/lollypop.svg
|1617| •••••••••••d="m•106.42383,889.60156•c•-2.2448,-0.0524•-4.09304,1.75264•-4.09375,3.99805•l•0,32.64453•0,32.64453•c•-4e-5,3.07923•3.33305,5.004•6,3.46485•l•28.26953,-16.32227•28.27148,-16.32227•c•2.66559,-1.54001•2.66559,-5.38772•0,-6.92773•l•-28.27148,-16.32227•-28.26953,-16.32226•c•-0.58054,-0.3353•-1.23603,-0.51932•-1.90625,-0.53516•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (338 > 79)
data/icons/hicolor/lollypop.svg
|1625| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient4696);stroke-width:5.56384325;stroke-opacity:1;filter:url(#filter4686)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (150 > 79)
data/icons/hicolor/lollypop.svg
|1631| •••••••••••transform="matrix(0.32105564,0.6625046,-0.6625046,0.32105564,-9.500225,238.17757)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (93 > 79)
data/icons/hicolor/lollypop.svg
|1637| •••••••••••style="opacity:0.56800022;fill:#ffffff;fill-opacity:0.83673473;stroke:none;stroke-width:4;stroke-linecap:round;stroke-linejoin:miter;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:0;filter:url(#filter4647)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (230 > 79)
data/icons/hicolor/lollypop.svg
|1644| •••••••••••style="opacity:0.17700004;fill:none;fill-opacity:0.08163267;stroke:#ffffff;stroke-width:6.31511879;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter5375)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (239 > 79)
data/icons/hicolor/lollypop.svg
|1646| •••••••••••style="opacity:1;fill:none;fill-opacity:1;stroke:url(#linearGradient5494);stroke-width:2.01202369;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (211 > 79)
data/icons/hicolor/lollypop.svg
|1657| •••••••••••style="opacity:0.60100002;fill:none;fill-opacity:1;stroke:url(#linearGradient5538);stroke-width:1.95211279;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter5676)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (247 > 79)
data/icons/hicolor/lollypop.svg
|1661| •••••••••••transform="matrix(-0.49997726,-0.86603853,0.86601227,-0.50002274,0,0)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (81 > 79)
data/icons/hicolor/lollypop.svg
|1665| •••••••••••style="opacity:0.519;fill:none;fill-opacity:1;stroke:url(#linearGradient5682);stroke-width:2.01202369;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (218 > 79)
data/icons/hicolor/lollypop.svg
|1668| •••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:0.597;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:none;fill-opacity:1;fill-rule:nonzero;stroke:url(#radialGradient6175);stroke-width:2.01202369;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1033 > 79)
data/icons/hicolor/lollypop.svg
|1669| •••••••••••d="m•156.73753,922.75301•-21.57057,-12.44982•-21.56655,-12.4498•c•-0.44291,-0.25576•-0.94347,-0.39628•-1.4548,-0.40836•-1.71267,-0.0399•-3.12238,1.33695•-3.12291,3.04959•l•0,24.89962•0,24.89761"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (205 > 79)
data/icons/hicolor/lollypop.svg
|1675| •••••••••••style="opacity:0.51000001;fill:none;fill-opacity:1;stroke:#bf155b;stroke-width:2.01202369;stroke-opacity:1;filter:url(#filter6277)"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (142 > 79)
data/icons/hicolor/lollypop.svg
|1676| •••••••••••d="m•105.17325,806.18572•c•-3.06859,0.56361•-6.11393,1.24721•-9.129005,2.04923•-3.838255,1.06506•-7.62084,2.32142•-11.333578,3.76438•-3.712189,1.44307•-7.34989,3.07087•-10.899472,4.87732•-3.549153,1.80656•-7.005749,3.78947•-10.35684,5.94129•-3.351877,2.15253•-6.593991,4.47137•-9.714191,6.94783•-3.119992,2.47544•-6.114241,5.10535•-8.971529,7.87988•-0.367219,0.38909•-0.731819,0.78065•-1.093777,1.17464•2.60205,17.85956•16.832359,40.03752•30.863064,55.74236•-4.76734,8.84435•-7.265993,18.73329•-7.272057,28.78068•0.02104,2.87431•0.246096,5.7435•0.673482,8.58593•-20.257302,-9.18513•-43.077023,-26.53494•-52.798465,-47.36396•-0.440667,1.15171•-0.863474,2.31018•-1.268271,3.47498•-1.176789,3.80495•-2.162562,7.66637•-2.953625,11.56979•-0.79154,3.90311•-1.3874065,7.84335•-1.7853678,11.80598•-0.39733,3.96334•-0.5961891,7.94407•-0.5958321,11.92728•-4.394e-4,2.81936•0.098928,5.63785•0.2979155,8.45018•0.282275,3.97319•0.763088,7.92978•1.4406374,11.85493•0.625626,3.51826•1.408798,7.00668•2.347153,10.45473•16.778133,6.68355•43.114514,5.45001•63.748015,1.14301•6.818545,11.02763•16.987182,19.58379•29.018153,24.41667•-18.071844,12.93645•-44.490188,24.02095•-67.37308,22.03245•1.384097,1.665•2.813203,3.2921•4.285735,4.8794•2.774977,2.8571•5.691103,5.5737•8.737453,8.1395•3.046107,2.5658•6.218619,4.9777•9.505651,7.2266•3.287242,2.2488•6.684891,4.3319•10.180217,6.2413•3.495379,1.9096•7.084075,3.6433•10.752641,5.1944•3.66896,1.5509•7.413193,2.9174•11.218668,4.0942•1.438565,0.3959•2.884421,0.7648•4.336807,1.1066•14.138748,-11.1844•26.206378,-34.5828•32.780368,-54.56406•12.95816,-0.38251•25.45395,-4.90132•35.65955,-12.89544•2.15922,22.12638•-1.46693,50.5581•-14.64692,69.3832•3.06859,-0.5636•6.11393,-1.2473•9.129,-2.0493•3.83826,-1.0651•7.62084,-2.3214•11.33358,-3.7644•3.71219,-1.4431•7.34989,-3.0709•10.89947,-4.8773•3.54915,-1.8066•7.00575,-3.7895•10.35684,-5.9413•3.35188,-2.1525•6.59399,-4.4714•9.71419,-6.9478•3.11999,-2.4754•6.11424,-5.1054•8.97153,-7.8799•0.36722,-0.3891•0.73182,-0.7806•1.09378,-1.1746•-2.60204,-17.85957•-16.83236,-40.03755•-30.86307,-55.74238•4.76735,-8.84435•7.266,-18.7333•7.27207,-28.78069•-0.021,-2.8743•-0.24611,-5.74349•-0.6735,-8.58592•20.25731,9.18513•43.07704,26.53494•52.79848,47.36396•0.44067,-1.15171•0.86347,-2.31018•1.26827,-3.47499•1.17679,-3.80495•2.16256,-7.66636•2.95362,-11.56978•0.79154,-3.90311•1.38741,-7.84335•1.78537,-11.80598•0.39733,-3.96334•0.59619,-7.94408•0.59583,-11.92729•4.4e-4,-2.81936•-0.0989,-5.63784•-0.29791,-8.45017•-0.28228,-3.97319•-0.76309,-7.92978•-1.44064,-11.85493•-0.62776,-3.53416•-1.41449,-7.03823•-2.35779,-10.50154•-20.56165,-7.32804•-45.89823,-4.79548•-63.74906,-1.11372•-6.81835,-11.01918•-16.98234,-19.56874•-29.00647,-24.39915•18.07184,-12.93645•44.49019,-24.02091•67.37307,-22.03241•-1.38409,-1.66502•-2.8132,-3.2921•-4.28573,-4.87944•-2.77498,-2.85712•-5.6911,-5.57368•-8.73745,-8.13949•-3.04611,-2.56581•-6.21862,-4.97769•-9.50565,-7.22659•-3.28724,-2.24885•-6.68489,-4.3319•-10.18022,-6.24135•-3.49538,-1.90963•-7.08407,-3.64325•-10.75264,-5.19438•-3.66896,-1.55092•-7.41319,-2.91736•-11.21867,-4.09421•-1.42662,-0.39262•-2.86041,-0.75869•-4.30063,-1.09804•-14.14688,11.18369•-26.2293,34.57475•-32.8107,54.55552•-12.96018,0.38127•-25.4582,4.90015•-35.665394,12.89544•-2.15922,-22.12637•1.466931,-50.55807•14.646924,-69.38315•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3322 > 79)
data/icons/hicolor/lollypop.svg
|1678| •••••••••••sodipodi:nodetypes="ccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (98 > 79)
data/icons/hicolor/lollypop.svg
|1682| •••••••••••style="opacity:0.11499999;fill:none;fill-opacity:1;stroke:#ffffff;stroke-width:6.57629967;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (203 > 79)
data/icons/hicolor/lollypop.svg
|1683| •••••••••••d="m•32.358044,901.23762•c•0.02657,-5.66368•3.585099,-18.46553•13.194775,-25.23246"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (94 > 79)
data/icons/hicolor/lollypop.svg
|1691| •••••••••••d="m•137.66197,820.66774•c•0,2.99924•-5.50895,0.0597•-12.3046,0.0597•-6.79565,0•-12.30461,2.93956•-12.30461,-0.0597•0,-2.99926•5.50896,-5.43063•12.30461,-5.43063•6.79565,0•12.3046,2.43137•12.3046,5.43063•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (217 > 79)
data/icons/hicolor/lollypop.svg
|1692| •••••••••••style="opacity:0.16000001;fill:#ffffff;fill-opacity:0.414966;stroke:none;stroke-width:2;stroke-opacity:1;filter:url(#filter5051)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (143 > 79)
data/icons/hicolor/lollypop.svg
|1703| •••••••••••style="opacity:0.51599995;fill:#333333;fill-opacity:1;stroke:none;stroke-width:2.68092012;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter10986)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (231 > 79)
data/icons/hicolor/lollypop.svg
|1712| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5255);fill-opacity:1;stroke:url(#linearGradient5257);stroke-width:0.34703273;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (273 > 79)
data/icons/hicolor/lollypop.svg
|1715| •••••••••••••style="display:inline;opacity:1;fill:url(#radialGradient5261);fill-opacity:1;stroke:none;stroke-width:0.98192221;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (165 > 79)
data/icons/hicolor/lollypop.svg
|1716| •••••••••••••d="m•309.6036,221.77878•c•-0.18772,0.0345•-0.37401,0.0764•-0.55846,0.12535•-0.2348,0.0651•-0.46619,0.14202•-0.69331,0.23028•-0.22708,0.0882•-0.44964,0.18786•-0.66678,0.29837•-0.21711,0.11053•-0.42857,0.23182•-0.63356,0.36346•-0.20506,0.13167•-0.40338,0.27354•-0.59426,0.42503•-0.19086,0.15144•-0.37403,0.31231•-0.54882,0.48203•-0.0225,0.0238•-0.0448,0.0478•-0.0669,0.0717•0.15918,1.09252•0.49822,2.09893•1.46702,3.18335•-0.32917,0.61068•-0.50172,1.29351•-0.50212,1.98728•10e-4,0.19845•0.017,0.39658•0.0465,0.59283•-1.39874,-0.63422•-2.16224,-1.69087•-2.75694,-2.96507•-0.027,0.0705•-0.0528,0.14134•-0.0777,0.2126•-0.0718,0.23275•-0.13229,0.46898•-0.18068,0.70775•-0.0484,0.23877•-0.0849,0.47982•-0.10922,0.72223•-0.0243,0.24245•-0.0365,0.48597•-0.0365,0.72964•-3e-5,0.17248•0.005,0.34489•0.0182,0.51693•0.0172,0.24307•0.0468,0.48511•0.088,0.72522•0.0382,0.21522•0.0863,0.42862•0.14359,0.63955•1.02639,0.40887•2.06843,0.61857•3.49315,0.32119•0.4708,0.76145•1.17295,1.35225•2.00367,1.68595•-1.24784,0.89326•-2.54358,1.02594•-3.94341,0.90428•0.0846,0.10194•0.1721,0.20141•0.26217,0.29851•0.16977,0.17477•0.34814,0.34098•0.5345,0.49793•0.18635,0.15697•0.38043,0.3045•0.5815,0.44208•0.20109,0.13757•0.40895,0.265•0.62277,0.3818•0.21383,0.11682•0.43336,0.22288•0.65778,0.31776•0.22443,0.0949•0.45351,0.17847•0.68628,0.25047•0.0879,0.0242•0.17647,0.0468•0.26531,0.0676•0.86494,-0.68421•1.56567,-1.48045•2.01957,-2.86013•0.89477,-0.0265•1.75759,-0.33844•2.46226,-0.89042•0.14911,1.5278•-0.38482,2.71663•-1.19108,3.86823•0.18772,-0.0345•0.37401,-0.0763•0.55845,-0.12536•0.23479,-0.0651•0.46619,-0.14202•0.69331,-0.23028•0.22709,-0.0882•0.44965,-0.18786•0.66678,-0.29837•0.21711,-0.11051•0.42858,-0.23182•0.63357,-0.36347•0.20505,-0.13164•0.40338,-0.27351•0.59426,-0.42501•0.19085,-0.15143•0.37403,-0.31233•0.54882,-0.48205•0.0225,-0.0239•0.0448,-0.0478•0.0669,-0.0717•-0.15918,-1.09254•-0.49822,-2.09893•-1.46701,-3.18334•0.32917,-0.61071•0.50171,-1.2935•0.50211,-1.98726•-0.001,-0.19848•-0.017,-0.39659•-0.0465,-0.59286•1.39874,0.63422•2.16223,1.69086•2.75694,2.96505•0.027,-0.0704•0.0528,-0.14132•0.0777,-0.21257•0.0718,-0.23276•0.13229,-0.469•0.18068,-0.70779•0.0484,-0.23875•0.0849,-0.47979•0.10922,-0.7222•0.0243,-0.24246•0.0364,-0.48599•0.0364,-0.72964•3e-5,-0.17249•-0.005,-0.3449•-0.0181,-0.51694•-0.0172,-0.24306•-0.0468,-0.4851•-0.088,-0.72522•-0.0384,-0.2162•-0.0865,-0.43054•-0.14424,-0.6424•-1.25785,-0.4483•-2.26072,-0.57373•-3.49331,-0.31955•-0.47081,-0.76085•-1.17261,-1.3512•-2.00286,-1.68474•1.24785,-0.89324•2.54358,-1.02596•3.94341,-0.90432•-0.0846,-0.10184•-0.17209,-0.20138•-0.26217,-0.29847•-0.16976,-0.1748•-0.34814,-0.34097•-0.5345,-0.49792•-0.18634,-0.15697•-0.38042,-0.30453•-0.5815,-0.4421•-0.20109,-0.13758•-0.40894,-0.265•-0.62277,-0.38181•-0.21382,-0.11681•-0.43335,-0.22287•-0.65777,-0.31775•-0.22444,-0.0949•-0.45352,-0.17848•-0.68629,-0.25046•-0.0872,-0.024•-0.175,-0.0465•-0.26309,-0.0672•-0.86543,0.68414•-1.56697,1.47995•-2.02141,2.85959•-0.89488,0.0264•-1.75786,0.33834•-2.46264,0.89043•-0.14911,-1.5278•0.38482,-2.71662•1.19109,-3.86823•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (3082 > 79)
data/icons/hicolor/lollypop.svg
|1718| •••••••••••••sodipodi:nodetypes="cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (101 > 79)
data/icons/hicolor/lollypop.svg
|1720| •••••••••••••style="color:#000000;font-style:normal;font-variant:normal;font-weight:normal;font-stretch:normal;font-size:medium;line-height:normal;font-family:sans-serif;text-indent:0;text-align:start;text-decoration:none;text-decoration-line:none;text-decoration-style:solid;text-decoration-color:#000000;letter-spacing:normal;word-spacing:normal;text-transform:none;direction:ltr;block-progression:tb;writing-mode:lr-tb;baseline-shift:baseline;text-anchor:start;white-space:normal;clip-rule:nonzero;display:inline;overflow:visible;visibility:visible;opacity:1;isolation:auto;mix-blend-mode:normal;color-interpolation:sRGB;color-interpolation-filters:linearRGB;solid-color:#000000;solid-opacity:1;fill:url(#radialGradient5263);fill-opacity:1;fill-rule:nonzero;stroke:none;stroke-width:1;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-dashoffset:0;stroke-opacity:1;color-rendering:auto;image-rendering:auto;shape-rendering:auto;text-rendering:auto;enable-background:accumulate"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (1022 > 79)
data/icons/hicolor/lollypop.svg
|1721| •••••••••••••d="m•309.33809,226.53375•c•-0.15111,-0.004•-0.27553,0.11794•-0.27558,0.26907•l•0,2.19695•0,2.19694•c•0,0.20722•0.22438,0.33676•0.40391,0.23318•l•1.90305,-1.09847•1.90319,-1.09848•c•0.17945,-0.10358•0.17945,-0.36259•0,-0.46623•l•-1.90319,-1.09846•-1.90305,-1.09848•c•-0.0392,-0.0226•-0.0832,-0.035•-0.12833,-0.0361•z"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (329 > 79)
data/icons/hicolor/lollypop.svg
|1731| •••••••••••••style="display:inline;opacity:0.356;fill:none;fill-opacity:1;stroke:url(#linearGradient5265);stroke-width:0.69406551;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6749);enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (281 > 79)
data/icons/hicolor/lollypop.svg
|1733| •••••••••••••style="display:inline;opacity:0.4;fill:none;fill-opacity:1;stroke:url(#linearGradient6755);stroke-width:1.54915619;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;filter:url(#filter6891);enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (276 > 79)
data/icons/hicolor/lollypop.svg
|1738| •••••••••••••transform="matrix(0.89605621,0,0,-0.89605621,32.326515,434.19687)"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (82 > 79)
data/icons/hicolor/lollypop.svg
|1740| •••••••••••••style="display:inline;opacity:0.5270004;fill:none;fill-opacity:1;stroke:url(#linearGradient5259);stroke-width:0.34908462;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (258 > 79)
data/icons/hicolor/lollypop.svg
|1750| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient9898);stroke-width:0.34908459;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"•/>
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (262 > 79)
data/icons/hicolor/lollypop.svg
|1752| •••••••••••••style="display:inline;opacity:0.25200004;fill:none;fill-opacity:1;stroke:url(#linearGradient6765);stroke-width:0.34908459;stroke-linecap:round;stroke-linejoin:round;stroke-miterlimit:4;stroke-dasharray:none;stroke-opacity:1;enable-background:new"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (259 > 79)
Executing section yaml...
.travis.yml
|   5| •-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:0.8•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-quickstart•--ci;•coala-ci"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (179 > 79)
.travis.yml
|   1| language:•generic
|    | [NORMAL] YAMLLintBear:
|    | missing document start "---" (document-start)
.travis.yml
|   5| •-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:0.8•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-quickstart•--ci;•coala-ci"
|    | [MAJOR] YAMLLintBear:
|    | no new line character at the end of file (new-line-at-end-of-file)
.travis.yml
|   5| •-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:0.8•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-quickstart•--ci;•coala-ci"
|    | [MAJOR] YAMLLintBear:
|    | line too long (180 > 80 characters) (line-length)
```

# Auto-Fixes

- [apply-patches-sans-whitespace-changes.diff](https://github.com/Z-Fikar/lollypop/blob/dnm-coala-ci-auto-patched/apply-patches-sans-whitespace-changes.diff) : Output of `- git --no-pager diff --cached --find-renames --ignore-all-space --ignore-blank-lines`
- [apply-patches-with-whitespace-changes.diff](https://github.com/Z-Fikar/lollypop/blob/dnm-coala-ci-auto-patched/apply-patches-with-whitespace-changes.diff) : Output of `- git --no-pager diff --cached --find-renames --exit-code`

## Problems that Auto-Fixed

- There are Invalid/Broken link.
- File name doesn't follow snake naming-convention which is separating word using underscore character `_`.
- XML can be formatted better.
- The code doesn't comply with PEP8:
  + Only found one blank line between top-level function.
  + Invalid Indentation

## Problems that created after Auto-Fixes

- Invalid Header in Markdown, `\# Header`.
- Line code in XML is become longer.
- There are some links which is supposed to be like that because it is used for manipulation string.