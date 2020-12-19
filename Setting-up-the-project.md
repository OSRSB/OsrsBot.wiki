Project setup can be done by cloning the repository here in your IDE or manually setting it up.
Because it is depends on RL it similarly requires the lombok plugin (in whatever IDE you choose, unlike RL)

If you choose to clone it from a version control the URL is fairly straightforward: 
`https://github.com/GigiaJ/RSB`

Afterwords you don't have any of the silliness of building RuneLite and none of their lovely Maven compile issues will occur as the project now utilizes gradle to import runelite builds and removes the need to build it and place it within runelite.
In the future, however, the walker may be separated from the build.