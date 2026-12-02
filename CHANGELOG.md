# Change Logs

## v0.0.6

 - fix bug: colors depended on how many times the chart was drawn ( the legend, in a different order than the marks, took colors first, and setting the palette reset that only on the first draw ), so the editor and the shared page could color categories differently. colors are now assigned in data order ( first appearance gets the first color ). snapshots updated


## v0.0.5

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.4

 - rework the chart: bubbles are placed along the x axis by `xpos`, sized by `radius`, colored by `color`
   - add an x axis ( `xaxis`, axis preset ), a legend ( `legend` ) and a tooltip ( `tip` )
   - bubbles stay inside the plot area, and are sized to cover about 40% of it ( `bubble.size` scales it )
   - bubbles are drawn semi-transparent with an outline ( `bubble.opacity`, `bubble.stroke`, `bubble.stroke-width` ),
     and `bubble.gap` keeps space between them
   - `split.enabled` puts each group on its own row ( with the group name and a divider ). it replaces clicking
     the chart to split by color
   - labels inside bubbles ( `label.show`: value / name / none, `label.format`, `label.font` ) are hidden when they
     don't fit; the tooltip shows them on hover
   - `color` is categorical now ( `C` ): one color per group, with a legend to show / hide groups. numbers still
     work as group names
   - add the `name` dimension, used by labels and the tooltip; `radius` is optional ( same size without it )
 - add `tabinfo`: descriptions ( en / zh-TW ) of the config sections ( needs @plotdb/chart >= 3.17.0 )
 - drop the `d3-force-boundary` dependency: bubbles are clamped to the plot area directly


## v0.0.3

 - pin `d3-force-boundary` to 0.0.3 ( it was unversioned, so the latest was loaded; 0.0.3 is what was loaded already, layout unchanged )
 - devDependencies: @makechart/viewer ^0.0.8 ( every case checks mod.tabinfo ), refresh the test snapshots ( they were taken with d3-force 3.0.1 / d3-force-boundary 0.0.2 from node_modules, now the declared versions are loaded )

## v0.0.2

 - extend the lite base ( `@makechart/base` `lite/index.html`, no d3 ): needs `@makechart/base` >= 0.2.0
   and `@plotdb/chart` >= 3.7.0
   d3 is replaced by `d3-force` ( with `d3-dispatch`, `d3-quadtree`, `d3-timer` ) and `d3-force-boundary`
 - fix bug: it didn't render at all. layout is now disabled ( it has no layout markup ), the svg is
   positioned at the top left, and the simulation is actually started
 - fix bug: `d3-force-boundary` was used but not loaded
 - fix bug: `root.seed` was used instead of `@seed`
 - fix bug: clicking before the simulation is ready threw
 - remove debug alpha text
 - fix bug: labels blocked hovering ( `pointer-event` instead of `pointer-events` )
 - add test cases ( `test/index.ls`, run with `npm test` via `@makechart/viewer` )


## v0.0.1

init release
