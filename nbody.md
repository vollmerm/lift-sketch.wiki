Accelerate
==========

```Haskell
-- Naive2.hs
-- | Calculate accelerations on these particles in a naïve O(n^2) way.
--
--   This maps a _sequential_ reduction to get the total contribution for this
--   body from all other bodies in the system.
--
calcAccels :: Exp R -> Acc (Vector PointMass) -> Acc (Vector Accel)
calcAccels epsilon bodies
  = let move body       = A.sfoldl (\acc next -> acc .+. accel epsilon body next)
                                   (vec 0)
                                   (constant Z)
                                   bodies
    in
    A.map move bodies

accel   :: Exp R                -- ^ Smoothing parameter
        -> Exp PointMass        -- ^ The point being accelerated
        -> Exp PointMass        -- ^ Neighbouring point
        -> Exp Accel
accel epsilon pmi pmj = s *. r
  where
    mj          = massOfPointMass pmj
    r           = positionOfPointMass pmj .-. positionOfPointMass pmi
    rsqr        = dot r r + epsilon * epsilon
    invr        = 1 / sqrt rsqr
    invr3       = invr * invr * invr
    s           = mj * invr3


-- Body ------------------------------------------------------------------------
--

-- | Make a stationary Body of unit mass
--
unitBody :: Exp (Vec R) -> Exp Body
unitBody pos = lift (pointmass, vec 0, vec 0)
  where
    pointmass = lift (pos, constant 1)          :: Exp PointMass

-- | Take the Velocity of a Body
--
velocityOfBody :: Exp Body -> Exp Velocity
velocityOfBody body = vel
  where
    (_, vel, _) = unlift body   :: (Exp PointMass, Exp Velocity, Exp Accel)

-- | Take the Acceleration of a Body
--
accelOfBody :: Exp Body -> Exp Accel
accelOfBody body = acc
  where
    (_, _, acc) = unlift body   :: (Exp PointMass, Exp Velocity, Exp Accel)

-- | Take the PointMass of a Body
--
pointMassOfBody :: Exp Body -> Exp PointMass
pointMassOfBody body = mp
  where
    (mp, _, _)  = unlift body   :: (Exp PointMass, Exp Velocity, Exp Accel)

-- | Take the position or mass of a PointMass
--
positionOfPointMass :: Exp PointMass -> Exp Position
positionOfPointMass = A.fst

massOfPointMass :: Exp PointMass -> Exp Mass
massOfPointMass = A.snd


```

CUDA code:

```C
#include <accelerate_cuda.h>
extern "C" __global__ void map (const Int64 shIn0_0, const float * __restrict__ arrIn0_3, const float * __restrict__ arrIn0_2, const float * __restrict__ arrIn0_1, const float * __restrict__ arrIn0_0, const Int64 shOut_0, float * __restrict__ arrOut_2, float * __restrict__ arrOut_1, float * __restrict__ arrOut_0)
{
const int shapeSize = shOut_0;
const int gridSize = blockDim.x * gridDim.x;
int ix;

for (ix = blockDim.x * blockIdx.x + threadIdx.x; ix < shapeSize; ix += gridSize) {
const float x3 = arrIn0_3[ix];
const float x2 = arrIn0_2[ix];
const float x1 = arrIn0_1[ix];
float lv00;
float lv01;
float lv02;
Int64 lv03;
Word8 lv10;

lv03 = (Int64) 0;
lv02 = 0.0f;
lv01 = 0.0f;
lv00 = 0.0f;
lv10 = lv03 < shIn0_0;
while (lv10) {
const float v3 = arrIn0_3[lv03];
const float v4 = arrIn0_2[lv03];
const float v5 = arrIn0_1[lv03];
const float v6 = arrIn0_0[lv03];
const float v7 = v3 - x3;
const float v8 = v4 - x2;
const float v9 = v5 - x1;
const float v11 = v6 * ({ const float v10 = 1.0f / sqrtf(0.80999994f + (v7 * v7 + v8 * v8 + v9 * v9));  ; v10 * v10 * v10; });
const float v12 = v11 * v7;
const float v13 = v11 * v8;
const float v14 = v11 * v9;
const Int64 lv23 = (Int64) 1 + lv03;
const float lv22 = lv02 + v12;
const float lv21 = lv01 + v13;
const float lv20 = lv00 + v14;

lv03 = lv23;
lv02 = lv22;
lv01 = lv21;
lv00 = lv20;
lv10 = lv03 < shIn0_0;
}
arrOut_2[ix] = lv02;
arrOut_1[ix] = lv01;
arrOut_0[ix] = lv00;
}
}
```

Lift
====

https://bitbucket.org/cdubach/apart/src/396a0395bb5064712cba479f11d5ba55690f2da9/src/test/opencl/generator/TestBenchmark.scala?at=master#TestBenchmark.scala-198

```Scala
val calcAcc =
      UserFun("calcAcc",
              Array("x1", "y1", "z1", "x2", "y2", "z2", "mass2", "espSqr"),
              """|{
                |  float4 r = (x1 - x2, y1 - y2, z1 - z2, 0.0f);
                |  float distSqr = r.x + r.y + r.z;
                |  float invDist = 1.0f / sqrt(distSqr + espSqr);
                |  float invDistCube = invDist * invDist * invDist;
                |  float s = invDistCube * mass2;
                |  Tuple acc = {s * r.x, s * r.y, s * r.z};
                |  return acc;
                |}
                | """.stripMargin,
              Seq(Float, Float, Float, Float, Float, Float, Float, Float),
              TupleType(Float, Float, Float))

    val reduce =
      UserFun("reduce",
              Array("x", "y"),
              "{ Tuple t = {x._0 + y._0, x._1 + y._1, x._2 + y._2}; return t;}",
              Seq(TupleType(Float, Float, Float),
                  TupleType(Float, Float, Float)),
              TupleType(Float, Float, Float))

    val idT3 = UserFun("id", "x", "{ return x; }",
                       TupleType(Float, Float, Float),
                       TupleType(Float, Float, Float))

    val N = Var("N")

    val function =
      fun(
        ArrayType(Float, N),
        ArrayType(Float, N),
        ArrayType(Float, N),
        ArrayType(Float, N),
        Float,
        (x, y, z, mass, espSqr) =>
          MapGlb(fun(x1y1z1 =>

            toGlobal(MapSeq(idT3))

            o ReduceSeq(reduce, (0.0f, 0.0f, 0.0f))

            o toLocal(MapSeq(fun(x2y2z2 =>
                calcAcc(Get(x1y1z1, 0), Get(x1y1z1, 1), Get(x1y1z1, 2),
                        Get(x2y2z2, 0), Get(x2y2z2, 1), Get(x2y2z2, 2),
                        Get(x2y2z2, 3), espSqr))))

            $ Zip(x, y, z, mass)

          )) $ Zip(x, y, z, mass)
    )
```