# Convert HIR to LIR
```c++
// Copyright 2014 Project Vogue. All rights reserved.
// Use of this source code is governed by a BSD-style license that can be
// found in the LICENSE file.

#include "elang/lowering/generator.h"

#include "base/logging.h"
#include "elang/hir/instruction_visitor.h"
#include "elang/hir/values.h"
#include "elang/lir/basic_block_editor.h"
#include "elang/lir/function_editor.h"
#include "elang/lir/values.h"

namespace elang {
namespace lowering {

namespace {
//////////////////////////////////////////////////////////////////////
//
// BasicBlockGenerator
//
class BasicBlockGenerator final : public hir::InstructionVisitor {
 public:
   BasicBlockGenerator(lir::Factory* factory, lir::Function* function);
   ~BasicBlockGenerator() = default;

   void Generator(const hir::BasicBlock* hir_block);

 private:
  lir::NewBasicBlock(const hir::BasicBlock* hir_block);

#define V(Name, ...) \
  void Visit##Name(Name##Instruction* instruction) final;
  FOR_EACH_HIR_INSTRUCTION(V)
#undef V

  lir::BasicBlockEditor* block_;
  lir::Factory* const factory_;
  lir::Function* const function_;

  DISALLOW_COPY_AND_ASSIGN(BasicBlockGenerator);
};

BasicBlockGenerator::BasicBlockGenerator(lir::Factory* factory,
                                         lir::Function* function)
    : factory_(factory), function_(function) {
}

void BasicBlockGenerator::Generator(const hir::BasicBlock* hir_block) {
  auto const block = NewBasicBlock(hir_block);
  lir::BasicBlockEditor block(factory_, block);
  block_ = &block;
  for (auto const instruction : hir_block->instructions())
    const_cast<hir::Instruction*>(instruction)->Visit(this);
}

// hir::InstructionVisitor
void BasicBlockGenerator::VisitCall(hir::CallInstruction* instruction) {
  __assume(instruction);
}

void BasicBlockGenerator::VisitEnter(hir::EnterInstruction* instruction) {
  __assume(instruction);
}

void BasicBlockGenerator::VisitExit(hir::ExitInstruction* instruction) {
  __assume(instruction);
}

void BasicBlockGenerator::VisitReturn(hir::ReturnInstruction* instruction) {
  auto const value = instruction->value();
  if (value->is_float())
    ___ mov(xmm0, value);
  else if (!value->is_void())
    ___ mov(rax, value);
  ___ ret();
}

}  // namespace

//////////////////////////////////////////////////////////////////////
//
// Generator
//
lir::Function* Generator::Generate() {
  lir::FunctionEditor function(factory_, function_);
  BasicBlockGenerator generator(factory_);
  for (auto const hir_block : hir_function_->basic_blocks())
    generator.Generate(hir_block);
  return function_;
}

}  // namespace lowering
}  // namespace elang
```
