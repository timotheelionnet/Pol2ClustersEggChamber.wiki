This is the first step!
In this step, you will manually segment in 2D the masks for each egg chamber in the stack.
This is important to compare each egg chambers at equal stages.
This is done using the Fiji Macro `batchSaveEggChamberROIs.ijm`.
# launch the Macro
you will be prompted to pick: 

(1) your input folder - this is where the data is stored. Z stacks should be grouped by condition.

(2) the output folder - the output where the egg chamber masks will be stored
# circle egg chambers manually
The first z-stack of your data set will load:

![egg chamber tracing prompt](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/batchSaveEggChamberROIs/prompt.jpg)

And a prompt will appear. 

**Do not click OK just yet!**  

![freehand tracing example](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/batchSaveEggChamberROIs/Screen%20Shot%202023-05-12%20at%206.32.29%20PM.png)

Start tracing the outline of individual egg chambers manually using the Freehand selection tool.
(1) Trace the outline of one egg chamber:

![traced egg chamber](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/batchSaveEggChamberROIs/Screen%20Shot%202023-05-12%20at%206.56.23%20PM.png)

(2) Scroll through z to make sure at least 80% of the surface of each egg chamber nucleus falls within the mask. If incorrect, start tracing the egg chamber over. 

(3) If correct, save the outline by clicking Cmd+T. (This adds the current ROI to the ROI manager; you can open the ROI manager window if you want to remove some ROIs, but you do not need to have the ROI manager open for the script to do its thing.)

(4) Move on to the next egg chamber, and repeat. After all egg chambers of the z-stack are traced, your window should look something like this:

![all egg chambers traced](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/batchSaveEggChamberROIs/Screen%20Shot%202023-05-12%20at%206.58.04%20PM.png)

(5) Click ok. This will save the 2D masks in a dedicated subfolder of your output directory. Then the next z-stack of your data set will load and you can trace it just like the first one.

# Saved data
The script creates a subfolder in the output for each image of the data set, mirroring the input folder arborescence.
In the subfolder created for each image, you will find a sub-subfolder called `eggChamberSEG/`:

![eggchamberSEG subfolder](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/batchSaveEggChamberROIs/Screen%20Shot%202023-05-12%20at%207.01.16%20PM.png)

The eggChamberSEG subsubfolder contains 2D images corresponding to each of the egg chambers. Each image is a single mask, with values zero outside of the mask, while the inside pixels are set to the index of the ROI (the order in which you traced it). 

# Scoring the development stage

The folder also contains a text file called `eggChamberStages.csv`. This text file is a template for you to enter manually the developmental stage of each egg chamber. You can do this by visually comparing the mask for each of the egg chamber IDs with its z-stack and score the developmental stage visually. Then enter the stage in the second column and save the updated csv file.

![eggChamberstage.csv file](https://github.com/timotheelionnet/Pol2ClustersEggChamber/blob/main/doc/batchSaveEggChamberROIs/Screen%20Shot%202023-05-12%20at%207.06.18%20PM.png)

**Done!**


