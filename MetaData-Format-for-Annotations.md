Annotation format for Phase 2

### General Overview 

An annotation for a given image/object is currently stored as a nested JSON object; we will likely be wrapping this in the near future within a _meta_ object where all available annotations for _every_ annotation and annotator that has been applied to an object is visible within a single resource.


### How Annotations and Markups are Stored:
In Phase 2, we are using a superpixel/tile-based approach to image markup.  The actual coordinates/region that is marked up is stored as a separate PNG file that is a label map; so selecting all the voxels corresponding to index = 2 would extract a small region of the screen.  Please note that we are using two channels  ( R and alpha channel I believe) for the label map so we can support > 256 indexes.  



