This page is for discussing and tracking the ongoing development of support for bipartite graphs.

# Requirements

For now, we are only implementing adjacency maps for bipartite graphs. We are going to define it in the module `Algebra.Graph.Bipartite.AdjacencyMap` (henceforth `Bipartite.AdjacencyMap`).

Here is a suggested definition for the `AdjacencyMap`

```Haskell
module Algebra.Graph.Bipartite.AdjacencyMap where

newtype AdjacencyMap a b = BAM { leftToRight :: Map a (Set b), rightToLeft :: Map b (Set a) }
```

There should also be a construction function provided

```Haskell
import qualified Algebra.Graph.Graph as G
import qualified Algebra.Graph.AdjacencyMap as AM

fromGraph :: (Ord a, Ord b) => G.Graph (Either a b) -> AdjacencyMap a b
```

As we want to apply the existing algorithms, we might want to implement the inverse function

```Haskell
toAdjacencyMap :: (Ord a, Ord b) => AdjacencyMap a b -> AM.AdjacencyMap (Either a b)
```

### Discussion

Another option is to define the `Bipartite.AdjacencyMap` as below:

```Haskell
newtype AdjacencyMap a b = BAM { bam :: AM.AdjacencyMap (Either a b) }
```

So that we can just do the following:

```Haskell
toAdjacencyMap :: (Ord a, Ord b) => AdjacencyMap a b -> AM.AdjacencyMap (Either a b)
toAdjacencyMap = bam
```

Though this approach simplifies (and maybe optimizes) reusing existing algorithms, I find it rather unnatural. Another point is that it is not type-safe, though it is an internal data type and we can control the safety with proper testing.

**Vasily**: Personally, I don't find the optimization very useful. One needs to have a Graph to construct a `Bipartite.AdjacencyMap` and we have only a linear space overhead (and, maybe, n log n time overhead, I am not sure about time guarantees of maps in Haskell) for more reliability.

# Tasks

## Conversions

We might need the following conversion functions:

```Haskell
import qualified Algebra.Graph.Graph as G
import qualified Algebra.Graph.AdjacencyMap as AM

-- Ignores the edges between left and right vertices
fromGraph :: (Ord a, Ord b) => G.Graph (Either a b) -> AdjacencyMap a b

-- Discussion: Do we really need it?
toGraph :: (Ord a, Ord b) => AdjacencyMap a b -> G.Graph (Either a b)

-- Ignores the edges between left and right vertices
fromAdjacencyMap :: (Ord a, Ord b) => AM.AdjacencyMap (Either a b) -> AdjacencyMap a b

toAdjacencyMap :: (Ord a, Ord b) => AdjacencyMap a b -> AM.AdjacencyMap (Either a b)

-- Returns an edge between vertices of one part or a bipartite graph.
graphBipartiteCheck :: (Ord a, Ord b) => G.Graph (Either a b) -> Either (a, b) (AdjacencyMap a b)

adjacencyMapBipartiteCheck :: (Ord a, Ord b) => AM.AdjacencyMap (Either a b) -> Either (a, b) (AdjacencyMap a b)
```

### Another bit of discussion

We may provide some shortcuts for common combinations of functions above one may find useful, for example,

```Haskell
placeLabels :: Ord a => Graph a -> Graph (Either a a)
placeLabels = toGraph . fromGraph
```

## Alga-style construction primitives

Why don't we make it a `Graph.Class.Graph` instance?

```Haskell
import qualified Algebra.Graph.Class as GC

instance (Ord a, Ord b) => GC.Graph (AdjacencyMap a b) where
    type Vertex (AdjacencyMap a b) = Either a b
    -- empty :: AdjacencyMap a b
    empty = undefined
    -- vertex :: Either a b -> AdjacencyMap a b
    vertex = undefined
    -- overlay :: AdjacencyMap a b -> AdjacencyMap a b -> AdjacencyMap a b
    overlay = undefined
    -- connect :: AdjacencyMap a b -> AdjacencyMap a b -> AdjacencyMap a b
    connect = undefined
```

Of course, `connect` connects only proper pairs of vertices.