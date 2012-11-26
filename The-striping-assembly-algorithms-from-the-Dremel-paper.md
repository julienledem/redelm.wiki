To understand the examples given in the [Dremel paper](http://research.google.com/pubs/pub36632.html) it is useful to annotate the schema with the corresponding definition level and repetition level.
See example figure 2 and 3 in the paper 

## The paper uses the following schema as an example:
<pre>
message Document {
  required int64 DocId;
  optional group Links {
    repeated int64 Backward;
    repeated int64 Forward; }
  repeated group Name {
    repeated group Language {
      required string Code;
      optional string Country; }
    optional string Url; }}
</pre>

The schema can be seen as a tree whose leaves are primitive types. A column is created for each leaf.
So for this example we end up with 6 columns:
<pre>
DocId
Links.Backward
Links.Forward
Name.Language.Code
Name.Language.Country
Name.Url
</pre>
As some of the fields are repeated fields, we need extra pieces of information to be stored along with the data to allow re-assembling the records together.
That's what repetition and definition levels do.

## Column striping algorithm:
You can picture serializing a record as (depth-first) traversing a tree. Starting from the root of the record, follow down the first child until you reach a leaf. Children are either a different field or a different instance of a repeated field. When a leaf is reached write out the value for the corresponding column with the maximum definition level for this column (meaning it is defined) and the current repetition level (initially 0 as we start at the root). When an empty field is reached, write no value along with the definition level for the last defined level for all leaf nodes of the type bellow this node (and the current repetition level as well). When going back up the tree to find the next branch to follow down, the level where the last repetition was is the new current repetition level.

When a field is not defined, the definition level will be smaller than the definition level of this field.

## Record assembly
Let's say you want to reconstruct the record but need to access only one of the fields. Re-assembling the record is doing the same traversal of the tree over again. Pick the column for the field you need and reconstruct the record as follows: When a definition level is lower than the max stop going down at this level, once a leaf as been reached go down to the repetition level and start going down from there with the next value.

## Repetition and definition levels
One important thing to remember to understand the examples is that not every level of the tree needs a new definition or repetition level. Only repeated fields increment the repetition level, only non-required fields increment the definition level. As those levels are very small bounded values they can be encoded efficiently using a few bits.

Required fields are always defined and do not need a definition level. Non repeated fields do not need a repetition level.

Here is the schema annotated with the actual levels to help follow along the example in the paper:
![Schema annotated](https://github.com/julienledem/redelm/raw/master/doc/dremel_paper/schema.png)

[Dremel paper](http://research.google.com/pubs/pub36632.html)