# Machine Code Function

```c++
// Copyright 2014 Project Vogue. All rights reserved.
// Use of this source code is governed by a BSD-style license that can be
// found in the LICENSE file.

#ifndef ELANG_VM_MACHINE_CODE_FUNCTION_H_
#define ELANG_VM_MACHINE_CODE_FUNCTION_H_

#include "base/macros.h"
#include "elang/api/machine_code_builder.h"

namespace elang {
namespace vm {

typedef void (*EntryPoint)(void);

struct CodeAttribute {
  enum class Kind {
    Invalid,
    BasicBlockReference,
    FunctionReference,
    Float32Literal,
    Float64Literal,
    Int32Literal,
    Int64Literal,
    ObjectReference,
  };
  Kind 
  uint32_t code_offset : 20;
  
};

struct isa::SafePoint {
  // Code offset of safe point, e.g. function entry, branch, jump code.
  int code_offset;

  // ISA specific. For X64, each bit specifies whether holding object reference
  // or not for GPR, R0 to R15, holding value or not for FPR, XMM0 to XMM15.
  // Note: we save all GPR used FPR at safe point.
  std::vector<bool> register_usage;
  std::vector<bool> stack_usage;
};

//////////////////////////////////////////////////////////////////////
//
// MachineCodeFunction
//
// Represents C++ callable function which takes VM object references as
// |void*|. |MachineCodeFunction| doesn't have VM type information.
//
// VectorRef<T>: pointer to VM vector object which element type is VM
// type T.
//
class MachineCodeFunction final : public Collectable {
 public:
   EntryPoint entry_point() const { return entry_point_; }

 private:
  friend class MachineCodeFactory;

  MachineCodeFunction(
      EntryPoint entry_point,
      void* literal_data,
      VectorRef<CodeAttribute> attributes,
      VectorRef<isa::SafePoint> safe_points,
      VectorRef<SourceCodeMapEntry> source_code_map_entries);

  // Information for embedded object references in code:
  //  - relative address to another function
  //  - GC movable object address
  //  - |float32_t|, |float64_t|, |int32_t|, |int64_t| for disassembling.
  VectorRef<CodeAttribute> attribute_;

  // Copying GC will change |entry_point_|
  EntryPoint entry_point_;

  // GC movable literal data area referenced from machine code for machines
  // which have instruction cache and data cache.
  void* literal_data_;

  // List of safe points, pair of code offset and register usage, not used,
  // hold object reference, hold non-object value for both general purpose
  // register and floating-pointer register.
  VectorRef<isa::SafePoint> safe_points_;

  // List of pair of machine code offset and source code location id.
  VectorRef<SouceCodeMapEntry> source_code_map_entries_;

  DISALLOW_COPY_AND_ASSIGN(MachineCodeFunction);
};

}  // namespace vm
}  // namespace elang

#endif  // ELANG_VM_MACHINE_CODE_FUNCTION_H_
```
