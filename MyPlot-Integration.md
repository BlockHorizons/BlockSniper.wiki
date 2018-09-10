# BlockSniper MyPlot Integration <a href="https://github.com/BlockHorizons/BlockSniper"><img src="https://github.com/BlockHorizons/BlockSniper/blob/master/resources/BlockSniperLogo.png" width="50" height="50" align="right"></a>

BlockSniper has builtin integration with the MyPlot plugin, which can be found [here](https://poggit.pmmp.io/p/MyPlot/). The plugin is perfect for allowing players to have their own chunk of the world that they can build however they want. BlockSniper has a setting to enable MyPlot integration in the Configuration tab in the UI. Enabling this setting and having MyPlot installed will disallow players to use BlockSniper outside of their own plots. The same counts for operators by default.

=====

The following permissions should be granted to players to be able to use BlockSniper without being able to cause harm with it when MyPlot integration is enabled:
```
blocksniper.command.brush
blocksniper.command.undo
blocksniper.command.redo
blocksniper.type
blocksniper.shape
```

In order to allow a player to use BlockSniper whever he wants in a plot world, the following permission should be granted:
```
blocksniper-myplot.bypass
```

By default, only operators are allowed to use BlockSniper outside of plot worlds if MyPlot integration is enabled. Should a player without operator permissions need to use BlockSniper outside of the world, the following permission should be granted:
```
blocksniper-myplot.allow-outside
```
