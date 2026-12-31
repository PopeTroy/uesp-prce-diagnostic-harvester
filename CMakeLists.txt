cmake_minimum_required(VERSION 3.22)
project(uesp_prce_diagnostic_harvester VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(DH_SANDBOX_COUNT 6 CACHE STRING "Number of isolated diagnostic sandboxes")
set(DH_CYCLES_PER_SANDBOX 6000 CACHE STRING "Quantum clock cycles per sandbox (1:6000)")
set(DH_MANTLE_OVERFLOW_CYCLES 6000 CACHE STRING "Optional mantle overflow pool (42000 ceiling)")

option(DH_ENABLE_ORT_TRT "Enable ONNX Runtime C++ with TensorRT/CUDA execution providers" OFF)
option(DH_BUILD_TESTS "Build C++ unit and arbitration tests" ON)

add_library(dh_core INTERFACE)
target_include_directories(dh_core INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/cpp/include)
target_compile_definitions(dh_core INTERFACE
  DH_SANDBOX_COUNT=${DH_SANDBOX_COUNT}
  DH_CYCLES_PER_SANDBOX=${DH_CYCLES_PER_SANDBOX}
  DH_MANTLE_OVERFLOW_CYCLES=${DH_MANTLE_OVERFLOW_CYCLES}
)

if(DH_ENABLE_ORT_TRT)
  target_compile_definitions(dh_core INTERFACE DH_ENABLE_ORT_TRT=1)
endif()

if(DH_BUILD_TESTS)
  enable_testing()
endif()
