**Issue:** https://github.com/llvm/llvm-project/issues/194829

**Fix:** https://github.com/llvm/llvm-project/pull/196418

Reduced test case:
```cpp
__global__ void hipsmith_kernel(int8_t divisor, uint64_t *results) {
  uint64_t si1 = 4294967295u;
  uint64_t safe_div = si1 / divisor;
  *results = safe_div;
}
```

Miscompilation:
```yaml
# Execution Target: divisor = 1

[Expected] -O0 : 4294967295  # UINT32_MAX
[Actual]   -O1 : 127         # Miscompiled
```

Miscompilation during **AMDGPUISelLowering**:
* Tries to use faster 24bit division pipeline but the operands do not fit.
* A refactoring commit a 10 years ago (`81a7095`) moved precondition checks directly into the function 
* it mistakenly dropped the required bounds checks for the **unsigned** case.

```diff
diff --git a/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp b/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp
index e05213b2aaf9..73c8c4d45695 100644
--- a/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp
+++ b/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp
@@ -2000,18 +2000,27 @@ SDValue AMDGPUTargetLowering::LowerDIVREM24(SDValue Op, SelectionDAG &DAG,
                                             bool Sign) const {
   SDLoc DL(Op);
   EVT VT = Op.getValueType();

   SDValue LHS = Op.getOperand(0);
   SDValue RHS = Op.getOperand(1);
   MVT IntVT = MVT::i32;
   MVT FltVT = MVT::f32;
 
   unsigned LHSSignBits = DAG.ComputeNumSignBits(LHS);
-  if (LHSSignBits < 9)
-    return SDValue();
-
   unsigned RHSSignBits = DAG.ComputeNumSignBits(RHS);
-  if (RHSSignBits < 9)
-    return SDValue();
+
+  if (Sign) {
+    if (LHSSignBits < 9 || RHSSignBits < 9)
+      return SDValue();
+  } else {
+    APInt MustBeZero = APInt::getHighBitsSet(32, 8);
+    if (!DAG.MaskedValueIsZero(LHS, MustBeZero) ||
+        !DAG.MaskedValueIsZero(RHS, MustBeZero))
+      return SDValue();
+  }
 
   unsigned BitSize = VT.getSizeInBits();
   unsigned SignBits = std::min(LHSSignBits, RHSSignBits);
```