## Official packages

Bottles is officially distributed and supported in the following formats:
* Flatpak https://flathub.org/apps/details/com.usebottles.bottles
* AppImage https://github.com/bottlesdevs/Bottles/releases
* AUR https://aur.archlinux.org/packages/bottles/

Read the full documentation [here](https://docs.usebottles.com/getting-started/installation).

## Unofficial packages
[Here](https://forums.usebottles.com/d/6-list-of-unofficial-packages) you can find the updated list of unofficial Bottles packages.

### Dependencies
If your intent is to package Bottles in another format or bring it to a distribution's repositories, read below for the dependencies it needs to work:

| Name            | Version*   | Link*                                        |
| --------------- | -----------| -------------------------------------------- |
| **Python**      | 3.9+       | https://github.com/Python                    |
| PyYAML          | 5.0+       | https://github.com/yaml/pyyaml               |
| python-requests | 2.25+      | https://github.com/psf/requests              |
| python-urllib3  | 1.22+      | https://github.com/urllib3/urllib3           |
| python-chardet  | 3.0+       | https://github.com/chardet/chardet           |
| python-certifi  | 2019.11.28 | https://github.com/certifi/python-certifi    |
| python-idna     | 2.6+       | https://github.com/kjd/idna                  |
| python-markdown | 3.1+       | https://github.com/Python-Markdown/markdown  |
| patool          | 1.12+      | https://github.com/wummel/patool             |
| **Libraries**   |            |                                              |
| gtk3            | 3.24+      | n/a                                          |
| libhandy        | 1.4+       | n/a                                          |
| **Utilities**   |            |                                              |
| cabextract      | 1.9.0+     | https://www.cabextract.org.uk                |
| p7zip           | 16.02+     | https://github.com/jinfeihan57/p7zip         |
| xdpyinfo        | latest     | https://github.com/freedesktop/xdpyinfo      |
| **Optionals**   |            |                                              |
| gamemode        | 1.6+       | https://github.com/FeralInteractive/gamemode |
| libpcap         | 1.8+       | n/a                                          |
| libcapi20       | 3.27+      | n/a                                          |
| libbsd          | 0.8+       | n/a                                          |
| libcaca         | 0.9+       | n/a                                          |
| EasyTerm        | 0.1.8+     | https://github.com/bottlesdevs/EasyTerm      |
| wine            | 6.2+       | https://www.winehq.org                       |

*Version: this is the smallest version that should works. \
*Link: this is the link to the source code or the project, you should refer to you distribution.

