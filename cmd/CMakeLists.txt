add_executable(multi_main_VO multinocular_main_VO.cpp)
target_link_libraries(multi_main_VO lems_vo_slam 
                      -L/gpfs/data/bkimia/cchien3/yaml-cpp/bin/lib64 yaml-cpp
                      ${THIRD_PARTY_LIBS}
)