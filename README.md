AdvancedReplay 1.8.19-26.2

A community-maintained compatibility fork of AdvancedReplay for Minecraft 26.2.

AdvancedReplay is a Minecraft replay recording and playback plugin.

This fork focuses on adapting the original plugin to Minecraft 26.2 and maintaining compatibility with Paper servers.

Project Information
Information| Details
Project| AdvancedReplay 26.2
Fork version| 1.8.19-26.2
Original author| Jumper251
Maintainer| YOUR_GITHUB_USERNAME
Platform| Paper
Target Minecraft version| 26.2
License| GPL-3.0

Original Project

This project is based on the original AdvancedReplay developed by Jumper251.

Original repository:

https://github.com/Jumper251/AdvancedReplay

All original credits and copyright notices belong to their respective authors.

Changes & Improvements

Minecraft 26.2 Compatibility

- Added "V26_2" to the version enumeration.
- Updated Minecraft version detection logic.
- Modified "parseVersion()" to recognize the target version.

Packet Handling

- Modified "WrapperPlayServerPlayerInfo".
- Adjusted PlayerInfoData writing behavior.

Plugin Metadata

- Updated plugin version metadata to "1.8.19-26.2".
- 
Testing

Tested on a Minecraft 26.2 Paper server.

Feature| Status
Plugin loading| Tested
Replay recording| Tested
Replay playback| Tested
In-game playback| Successful

Testing was performed on the maintainer's own server.

Compatibility with other server configurations is not guaranteed.

Installation

1. Download the latest JAR from Releases.
2. Stop your Paper server.
3. Upload the JAR into the "plugins" directory.
4. Start the server.
5. Check the server console for errors.

Make sure required dependencies are installed.

Development Transparency

This fork was modified using AI-assisted development.

The maintainer identified compatibility issues, directed code modifications, deployed the plugin and performed practical testing.

No claim is made that the original code was independently authored by the maintainer.

Credits:

- Original developer: Jumper251
- Original project: AdvancedReplay
- Modification and maintenance: YOUR_GITHUB_USERNAME

Special thanks to the original AdvancedReplay contributors.

License

This project is distributed under the GNU General Public License v3.0.

The original copyright notices and license terms must be preserved.

See "LICENSE" for details
Disclaimer: This is an unofficial community fork and is not an official release of the original AdvancedReplay project.
