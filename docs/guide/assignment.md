# Haplotypes and assignment

## A haplogroup's haplotype

```jennifer
def h as lineage.MtHaplotype init mitoleaf.haplotype($t, "L0a1");
lineage.mtDesignations($h);
```

The motifs from the root down, with back mutations applied (see
[Motifs and back mutations](motifs.md)). The haplotype's one range is
`mitoleaf.WHOLE_GENOME`, `"1-16569"`, because a motif may name any position.

An observed haplotype usually covers only the control region (HVR-I, or the
whole CR), so the ranges disagree:

```jennifer
lineage.mtRangesAgree(mitoleaf.haplotype($t, "L0a1"), $observed);   # false
```

That is correct. `lineage` keeps "do the differences match" and "were these
sequenced alike" as separate questions, and `distance` and `assign` answer only
the first.

## Distance

```jennifer
mitoleaf.distance($t, "L0a1", $observed);
```

`lineage.mtDistance` over the two difference lists: a designation only one side
carries counts 1, so a position both carry with different bases counts 2. The
observed haplotype may carry one designation per position and insertion index;
`263G 263G` or `263G 263A` throws `kind: "mitoleaf"` from `distance` and
`assign` alike, since `lineage.mtDistance` would count the pair twice.

## Assignment

```jennifer
def m as mitoleaf.Match init mitoleaf.assign($t, $observed);
$m.haplogroup;
$m.distance;
```

The haplogroup with the smallest `distance`. One depth-first pass in document
order keeps one motif state and one running distance, adjusts both only for the
slots each node's motif touches, and undoes them on the way back up, so each
haplogroup is scored once in time proportional to its motif. Ties go to the first node reached: an ancestor beats an equally
distant descendant, and otherwise the earlier node in the file wins.

`assign` is a nearest-neighbour report, not a haplogroup call; the reasons are
in [Limitations](../project/limitations.md). Check the result against the tree:

```jennifer
for (def hg in mitoleaf.path($t, $m.haplogroup)) {
    io.printf("%s %v\n", $hg, mitoleaf.motif($t, $hg));
}
```

## Performance

`parse` and `assign` are the whole-tree operations: each is linear in the
number of haplogroups. Every other call works on one path or one haplogroup
and is cheap, and passing the `Tree` into the deck costs nothing extra.

Parse the tree once and reuse the `Tree`. `parse` parses every motif token once
into `Tree.ops`, so `assign`, `haplotype` and `distance` never re-parse one; it
builds a flat node list and assembles the tree in one pass, since threading the
`Tree` through a recursion would deep-copy the node map at every node.
`assign` avoids rebuilding each haplotype from the root, which would multiply
the work by the tree's depth, and walks with an explicit stack for the same
reason. To score one observation against the whole tree, call `assign` once
rather than `distance` once per haplogroup.
