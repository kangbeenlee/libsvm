cmake_minimum_required(VERSION 3.10)
project(LibSVM VERSION 1.0 LANGUAGES C CXX)

# 라이브러리 추가
add_library(svm STATIC svm.cpp)
add_library(LibSVM::svm ALIAS svm)

# 설치 설정
install(TARGETS svm
    EXPORT LibSVMTargets
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
    INCLUDES DESTINATION include
)

install(FILES svm.h DESTINATION include)

# Config 파일 생성
include(CMakePackageConfigHelpers)
write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/LibSVMConfigVersion.cmake"
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY AnyNewerVersion
)

# Config.cmake.in 파일 필요 (아래 설명 참고)
configure_package_config_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/LibSVMConfig.cmake.in"
  "${CMAKE_CURRENT_BINARY_DIR}/LibSVMConfig.cmake"
  INSTALL_DESTINATION lib/cmake/LibSVM
)

install(EXPORT LibSVMTargets
  FILE LibSVMTargets.cmake
  NAMESPACE LibSVM::
  DESTINATION lib/cmake/LibSVM
)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/LibSVMConfig.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/LibSVMConfigVersion.cmake"
  DESTINATION lib/cmake/LibSVM
)
