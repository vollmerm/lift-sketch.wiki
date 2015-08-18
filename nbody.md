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
extern "C" __global__ void map (const float * __restrict__ arrIn0_0, const Int64 shIn1_0, const float * __restrict__ arrIn1_9, const float * __restrict__ arrIn1_8, const float * __restrict__ arrIn1_7, const float * __restrict__ arrIn1_6, const float * __restrict__ arrIn1_5, const float * __restrict__ arrIn1_4, const float * __restrict__ arrIn1_3, const float * __restrict__ arrIn1_2, const float * __restrict__ arrIn1_1, const float * __restrict__ arrIn1_0, const Int64 shOut_0, float * __restrict__ arrOut_9, float * __restrict__ arrOut_8, float * __restrict__ arrOut_7, float * __restrict__ arrOut_6, float * __restrict__ arrOut_5, float * __restrict__ arrOut_4, float * __restrict__ arrOut_3, float * __restrict__ arrOut_2, float * __restrict__ arrOut_1, float * __restrict__ arrOut_0)
{
const int shapeSize = shOut_0;
const int gridSize = blockDim.x * gridDim.x;
int ix;

for (ix = blockDim.x * blockIdx.x + threadIdx.x; ix < shapeSize; ix += gridSize) {
const float x9 = arrIn1_9[ix];
const float x8 = arrIn1_8[ix];
const float x7 = arrIn1_7[ix];
const float x6 = arrIn1_6[ix];
const float x5 = arrIn1_5[ix];
const float x4 = arrIn1_4[ix];
const float x3 = arrIn1_3[ix];
float lv00;
float lv01;
float lv02;
Int64 lv03;
Word8 lv10;

lv03 = (Int64) 0;
lv02 = 0.0f;
lv01 = 0.0f;
lv00 = 0.0f;
lv10 = lv03 < shIn1_0;
while (lv10) {
const float v3 = arrIn1_9[lv03];
const float v4 = arrIn1_8[lv03];
const float v5 = arrIn1_7[lv03];
const float v6 = arrIn1_6[lv03];
const float v7 = v3 - x9;
const float v8 = v4 - x8;
const float v9 = v5 - x7;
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
lv10 = lv03 < shIn1_0;
}

const Int64 v15 = 0;
const float v16 = arrIn0_0[v15];
const float v17 = x6 * lv02;
const float v18 = x6 * lv01;
const float v19 = x6 * lv00;
const float v20 = v16 * x5;
const float v21 = v16 * x4;
const float v22 = v16 * x3;
const float v23 = v16 * v17;
const float v24 = v16 * v18;
const float v25 = v16 * v19;

arrOut_9[ix] = x9 + v20;
arrOut_8[ix] = x8 + v21;
arrOut_7[ix] = x7 + v22;
arrOut_6[ix] = x6;
arrOut_5[ix] = x5 + v23;
arrOut_4[ix] = x4 + v24;
arrOut_3[ix] = x3 + v25;
arrOut_2[ix] = v17;
arrOut_1[ix] = v18;
arrOut_0[ix] = v19;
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

    val update =
      UserFun("update",
              Array("x", "y", "z", "velX", "velY", "velZ", "mass",
                    "deltaT", "acceleration"),
      """|{
         |  float px = velX * deltaT + 0.5f * acceleration._0 * deltaT * deltaT;
         |  float py = velY * deltaT + 0.5f * acceleration._1 * deltaT * deltaT;
         |  float pz = velZ * deltaT + 0.5f * acceleration._2 * deltaT * deltaT;
         |  Tuple1 t = {x + px, y + py, z + pz,
         |              velX + acceleration._0 * deltaT,
         |              velY + acceleration._1 * deltaT,
         |              velZ + acceleration._2 * deltaT, mass};
         |  return t;
         |}
      """.stripMargin,
              Seq(Float, Float, Float, Float, Float, Float, Float,
                  Float, TupleType(Float, Float, Float)),
              TupleType(Float, Float, Float, Float, Float, Float, Float))

    val N = Var("N")

    val function = fun(
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      ArrayType(Float, N),
      Float,
      Float,
      (x, y, z, velX, velY, velZ, mass, espSqr, deltaT) =>
        MapGlb(fun(x1y1z1 =>

            toGlobal(MapSeq(fun(acceleration =>
              update(Get(x1y1z1, 0), Get(x1y1z1, 1), Get(x1y1z1, 2),
                     Get(x1y1z1, 3), Get(x1y1z1, 4), Get(x1y1z1, 5),
                     Get(x1y1z1, 6), deltaT, acceleration))))

          o ReduceSeq(reduce, (0.0f, 0.0f, 0.0f))

          o toLocal(MapSeq(fun(x2y2z2 =>
              calcAcc(Get(x1y1z1, 0), Get(x1y1z1, 1), Get(x1y1z1, 2),
                      Get(x2y2z2, 0), Get(x2y2z2, 1), Get(x2y2z2, 2),
                      Get(x2y2z2, 6), espSqr))))
                $ Zip(x, y, z, velX, velY, velZ, mass)

        )) $ Zip(x, y, z, velX, velY, velZ, mass)
    )
```


```OpenCL
#ifndef Tuple_float_float_float_DEFINED
#define Tuple_float_float_float_DEFINED
typedef struct {
  float _0;
  float _1;
  float _2;
} Tuple_float_float_float;
#endif
Tuple_float_float_float calcAcc(float x1, float y1, float z1, float x2, float y2, float z2, float mass2, float espSqr) {typedef Tuple_float_float_float Tuple; {
  float4 r = (x1 - x2, y1 - y2, z1 - z2, 0.0f);
  float distSqr = r.x + r.y + r.z;
  float invDist = 1.0f / sqrt(distSqr + espSqr);
  float invDistCube = invDist * invDist * invDist;
  float s = invDistCube * mass2;
  Tuple acc = {s * r.x, s * r.y, s * r.z};
  return acc;
}
 }
#ifndef Tuple_float_float_float_DEFINED
#define Tuple_float_float_float_DEFINED
typedef struct {
  float _0;
  float _1;
  float _2;
} Tuple_float_float_float;
#endif
Tuple_float_float_float reduce(Tuple_float_float_float x, Tuple_float_float_float y) {typedef Tuple_float_float_float Tuple; { Tuple t = {x._0 + y._0, x._1 + y._1, x._2 + y._2}; return t;}}
#ifndef Tuple_float_float_float_DEFINED
#define Tuple_float_float_float_DEFINED
typedef struct {
  float _0;
  float _1;
  float _2;
} Tuple_float_float_float;
#endif
#ifndef Tuple_float_float_float_float_float_float_float_DEFINED
#define Tuple_float_float_float_float_float_float_float_DEFINED
typedef struct {
  float _0;
  float _1;
  float _2;
  float _3;
  float _4;
  float _5;
  float _6;
} Tuple_float_float_float_float_float_float_float;
#endif
Tuple_float_float_float_float_float_float_float update(float x, float y, float z, float velX, float velY, float velZ, float mass, float deltaT, Tuple_float_float_float acceleration) {typedef Tuple_float_float_float Tuple0; typedef Tuple_float_float_float_float_float_float_float Tuple1;{
  float px = velX * deltaT + 0.5f * acceleration._0 * deltaT * deltaT;
  float py = velY * deltaT + 0.5f * acceleration._1 * deltaT * deltaT;
  float pz = velZ * deltaT + 0.5f * acceleration._2 * deltaT * deltaT;
  Tuple1 t = {x + px, y + py, z + pz,
              velX + acceleration._0 * deltaT,
              velY + acceleration._1 * deltaT,
              velZ + acceleration._2 * deltaT, mass};
  return t;
}
      }

kernel void KERNEL(global Tuple_float_float_float_float_float_float_float* v__33, const global float* restrict v__6, const global float* restrict v__7, const global float* restrict v__8, const global float* restrict v__9, const global float* restrict v__10, const global float* restrict v__11, const global float* restrict v__12, local Tuple_float_float_float* v__19, float v__13, float v__14, int v_N_0) {
  Tuple_float_float_float v__17;
  for (int v_gl_id_5 = get_global_id(0); v_gl_id_5 < v_N_0; v_gl_id_5 += get_global_size(0)) {
    Tuple_float_float_float v__89 = {0.0,0.0,0.0};
    v__17 = v__89;
    /* map_seq */
    for (int v_i_4 = 0; v_i_4 < v_N_0; v_i_4 += 1) {
      v__19[v_i_4] = calcAcc(v__6[v_gl_id_5], v__7[v_gl_id_5], v__8[v_gl_id_5], v__6[v_i_4], v__7[v_i_4], v__8[v_i_4], v__12[v_i_4], v__13);
    }
    /* map_seq */
    {
      /* reduce_seq */
      for (int v_i_3 = 0; v_i_3 < v_N_0; v_i_3 += 1) {
        v__17 = reduce(v__17, v__19[v_i_3]);
      }
      /* reduce_seq */
    }
    /* map_seq */
    {
      int v_i_2 = 0;
      v__33[v_gl_id_5] = update(v__6[v_gl_id_5], v__7[v_gl_id_5], v__8[v_gl_id_5], v__9[v_gl_id_5], v__10[v_gl_id_5], v__11[v_gl_id_5], v__12[v_gl_id_5], v__14, v__17);
    }
    /* map_seq */
  }
}
```