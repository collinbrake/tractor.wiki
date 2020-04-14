**WIP DRAFT** Design doc for the tractor-ng-v1, our first tractor. 

# Intro

farn-ng is developing a low cost autonomous electric tractor for the
market farmer.  The tractor is designed to help with a variety of
tasks that take place on a market farm, from bed prep, planting, weed
cultivation, to harvest. This is not your typical tractor; its small
and light weight, doesn't have a steering wheel, uses electric hub
motors, and e-bike batteries, 3d sensors, neural nets, and RTK GPS. It
will be familiar all the same, easy to maintain and extend, the tech
is straightforward, and in some ways the tractor is simpler than your
classic diesel hydraulic systems.

While the tractor is general purpose, it has a payload capacity, and
can drive on roads, pathways, and down beds, the first target is the
[market garden](https://en.wikipedia.org/wiki/Market_garden). We're
focused on the modern market garden, with 30 inch permanent beds, and
intensive plantings, and direct market sales as popularized by [Eliot
Coleman](http://fourseasonfarm.com/),
[J.M. Fortier](http://www.themarketgardener.com/), [Curtis
Stone](https://www.youtube.com/channel/UC-BlDCX__nCLs_ZF9meYQbw),
[Connor Crickmore](https://www.neversinkfarm.com/), [Richard
Perkins](http://www.ridgedalepermaculture.com), and so many more
amazing farmers. This type of farm enterprise exemplifies the change
in the food system farm-ng seeks to enable through open and
appropriate technology.

# Market Garden Overview
Overview of market garden tasks where the tractor is meant to be useful.  For farmers, this section represents the usecases for the tractor, but for engineers new to farming, this section is meant to be inspiration for deriving the requirements of the tractor.

Useful links for reading up:
* https://www.highmowingseeds.com/blog/the-next-generation-of-farm-tools/

## Bed Preparation
There are many resources and thoughts on bed preparation. The first tractor is meant to support low till permanent beds, where the soil doesn't have to be moved or deeply tilled, but rather the bed needs to be prepared for planting.
Some resources on this topic:
* [Eliot Coleman's 6 step bed preparation](https://www.johnnyseeds.com/growers-library/tools-supplies/eliot-colemans-6-step-bed-preparation-method.html?q=eliot%20coleman)
* TODO add more

1. Amendment spreading - based on the next crop's need, and soil testing or estimation of the soil state, nutrients, organic material, and added evenly to the beds surface, by hand or with a drop spreader.  Many nutrients are available in a dehydrated form, reducing the overall weight and volume required to transport them to the field.
1. Tilth - Amendments are mixed in to the top layer of the soil, and the soil surface's texture or tilth is made just right for planting, using a shallow tiller (e.g. the tilther) or harrow like tool. [![Tilther in action](https://img.youtube.com/vi/UHTHtDmHf78/0.jpg)](https://www.youtube.com/watch?v=UHTHtDmHf78 "Tilther")
1. Smooth and Firm Surface - Using a rake and roller to make the bed smooth, level and firm for direct seeding.

## Planting
Planting in a market garden results in plants at regular spacing, optimized for the crops nutrient, water, and light needs, along with weed cultivation and harvest considerations.
### Direct Seeding
Direct seeding is typically accomplished by pushing or dragging a precision seeder down the bed in straight lines. The seeder makes contact with the ground, digs a small furrow with a plow, has a hopper and seed metering device to drop the seeds at a given interval, and something dragged behind to close up the furrow. Common brands for seeders can be found on gardening tools websites such as [Johny's Seeds seeders page](https://www.johnnyseeds.com/tools-supplies/seeders/).

Seeds come in many sizes and have different depth, light and temperature requirements for proper germination.

### Transplanting
Plants are matured several weeks or months in a dense nursery setting such as a greenhouse or rack with lighting.  The plants, several inches in height, are then taken from dense trays and placed into the ground at the right spacing.  This has the advantage of better germination, earlier harvest dates, and is generally considered worth the effort by market farmers.

The Paperpot Transplanter is a machine that uses a paper chain seedling tray to help automate the planting process. ![](https://www.johnnyseeds.com/dw/image/v2/BBBW_PRD/on/demandware.static/-/Library-Sites-JSSSharedLibrary/default/dw6367bc48/images/catbanner/tools/transplanters_bn.jpg?sw=920)
## Weed Control
In a veggie garden, weeds are the constant invader, and must be kept to a minimum to prevent competition to the cash crop.
### Occultation
A popular method for organic growers is to force seeds to germinate in a warm damp environment and starve them by not allowing access to sunlight through the use of opaque [UV treated plastic tarps](http://www.themarketgardener.com/blog/six-best-tools-for-the-market-garden).  After 4-6 weeks in the spring or summer, most weeds can be completely killed using this method, leaving a bare soil to plant into.
### No-Dig/Mulch
Minimizing soil disturbance to prevent weed seeds coming to the surface where they can germinate successfully has been shown to be an effective method for weed control.  A deep 3-6 inch layer of mulch (compost, straw, woodchips) can also be used to prevent weeds in beds.

Plastic cloth or burlap may be used to cover the bed and holes made for the crop, such as strawberries or lettuce heads. This effectively prevents weed growth and has other benefits such as preventing strawberries from contacting the soil but some plastics bed covers are not reusable and this leads to a waste stream.

### Flame weeding/Stale Seedbed
Here, a bed is prepared, but before planting, it is allowed to rest for 1 or 2 weeks to allow germination of weeds that have been brought to the surface.  The weeds are killed through flame weeding. The cash crop can then be planted into the weed free bed.

 For crops that have a long germination time, such as carrots which might take 2 weeks, the carrots are planted along with a fast germinating crop such as radish.  When the radish emerges, the bed is flamed, killing the first set of weeds, and allowing the carrots to emerge a few days later into a stale bed.

Flame weeding is also effective for regular weed maintenance on paths between beds.  Several flame weeders are available on the market, and are usually a torch with a hood.
### Cultivation
Weekly to daily surface disturbance of beds and paths with simple rakes or hoes kills weeds at an early stage. The process is made easier by regularly spaced plantings so that the hoe may be dragged continuously along the length of the bed, or across the bed between plants.  When weeds are handled at this early stage, they are very fragile, and simple to deal with.  At tractor scale beds, weeding implements are dragged down the bed and take advantage of the same precise row spacing. Cultivation is most crucial before the cash crop gets to a size where it's canopy prevents weed competition.

## Harvest
For salad greens such as baby spinach and lettuce mixes, the quick-cut greens harvestor is an example of a harvest aid. https://farmersfriendllc.com/products/harvest/quick-cut-greens-harvester

Frequently, harvest involves bending over and cutting the crop, leading to sore backs and poor ergonomics.
Harvest also involves walking heavy totes to the pack shed. there are many clever carts to help with working low to the ground and transporting heavy loads.

# Tractor Overview
![An early design](https://raw.githubusercontent.com/wiki/farm-ng/tractor/images/tractor-v01-render01-2020-04-09.jpg)

The tractor is being designed with the market garden use-cases in mind. We're assuming that permanent beds, 30 inches wide, laid out in regular patterns with standard lengths and path widths, connected by well traveled roads to a barn or greenhouse, is generic enough to be useful to many market farmers. We're also considering this should be useful on a relatively small scale garden, say around 1/4 acres, and up to 2 or 3 acres of beds.  The cost of the tractor should be paid for quickly by the utility it brings to the operation, and be within the budget of an upstart farmer who lacks access to a large amount of capital.  The tractor must be easy to understand, and use, and easy to fix and add new tools and adapt to unforeseen usecases as we know farmers are quite creative.

Primary Features and Design Goals:
* Simple differential electric two wheel drive
  * High torque brushless DC hub motors meant for electric wheelbarrows, with 15" tires.  These are very low maintenance parts, and there are several vendors who sell similar products.  There are also many open source brushless motor controllers available on the market.
  * Diff drive allows the tractor to turn in place around the drive wheels.
  * Passive casters support the tractor, and follow the motion over most surfaces
* Tractor chassis has 36 inch high clearance across the width of the beds enough for most fully grown crops
  * Maximum flexibility for where the tractor may drive throughout the season, easily passing over most crops, with the wheels in the pathways.
* Passive implements
  * The first set of operations will be based on using existing implements which can be suspended from a toolbar or hitch, and carried, dragged or rolled on the ground in a straight line.
  * Support lateral and vertical positioning of the implement over the bed for straight row operations.
  * Planned support for drop spreading, tilthing, bed rolling, precision seeding, and mechanical weed cultivation, and material transport
* Accurate autonomous farm navigation using GPS and camera sensors
  * The tractor can repeatably drive up and down beds with centimeter level accuracy
  * The tractor can be sent on missions that involve visiting multiple beds or locations on the farm
  * Obstacles or traction issues handled gracefully
* Safety - We are striving for an inherently safe tractor, however the first few versions of the tractor may have limitations w.r.t. safety or full autonomy.  Some steps we are considering include:
  * Assessing the safety risks of the design with expert advisers.
  * Implementing best practices for electrical and control integrity.
  * Limiting the weight and speed of the tractor so that its unlikely to do serious harm if it runs into a person.
  * Driving only in one direction, and doing straight line and point turn based path planning.
  * Actively detect humans and animals to limit the chance of collision.
  * Extensive testing of the design and algorithms in the field.
* Easy to manufacture in low quantities
  * Off the shelf electronics where possible
  * Designed to be easily fabricated with widely available materials and tools


