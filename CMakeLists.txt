# SelfBot Remaster: plays a player's own character at the player's request (rotation, healing, support, avoidance), without making it a
# PlayerbotV2 bot. See docs/selfbot-remaster/CONCEPT.md. Off by default: build with -DBUILD_SELFBOT_REMASTER=1, then set
# SelfBotRemaster.Enable = 1.

option(BUILD_SELFBOT_REMASTER "Build the SelfBot Remaster module (.bot self, .selfbot, ForeverCore Selfbot Panel)" 0)
if(NOT BUILD_SELFBOT_REMASTER)
  return()
endif()

# The rotations are the LazyKey module's.
if(NOT TARGET lazy-key)
  message(FATAL_ERROR "SelfBot Remaster needs the LazyKey module: configure with -DBUILD_LAZY_KEY=1")
endif()

add_library(selfbot-remaster STATIC)
CollectAndAddSourceFiles(selfbot-remaster ${CMAKE_CURRENT_SOURCE_DIR}
  EXCLUDE
    ${CMAKE_CURRENT_SOURCE_DIR}/Addon
    ${CMAKE_CURRENT_SOURCE_DIR}/conf
    ${CMAKE_CURRENT_SOURCE_DIR}/tests
  HEADER_VISIBILITY PRIVATE)
target_include_directories(selfbot-remaster PRIVATE ${CMAKE_SOURCE_DIR}/src/modules/LazyKey)
target_link_libraries(selfbot-remaster
  PRIVATE
    trinity-core-interface
    lazy-key
  PUBLIC
    game-interface)

# With PlayerbotV2 in the build, a spec assigned to the character as a companion or alt bot is read from there, and a character a bot
# already drives is left alone.
if(TARGET playerbot-v2)
  target_link_libraries(selfbot-remaster PRIVATE playerbot-v2)
  target_include_directories(selfbot-remaster PRIVATE ${CMAKE_SOURCE_DIR}/src/modules/PlayerbotV2)
  target_compile_definitions(selfbot-remaster PRIVATE SELFBOT_WITH_PLAYERBOT_V2=1)
endif()

set_target_properties(selfbot-remaster PROPERTIES FOLDER "server")

trinity_add_module(selfbot-remaster AddSC_selfbot_remaster
  CONFIGS
    ${CMAKE_CURRENT_SOURCE_DIR}/conf/selfbot_remaster.conf.dist)

# Unit tests of the rules: target selfbot-remaster-tests
if(BUILD_TESTING)
  add_executable(selfbot-remaster-tests tests/SelfBotRemasterRules.cpp)
  target_include_directories(selfbot-remaster-tests PRIVATE ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_SOURCE_DIR}/tests)
  target_link_libraries(selfbot-remaster-tests PRIVATE trinity-core-interface game-interface Catch2::Catch2WithMain)
  set_target_properties(selfbot-remaster-tests PROPERTIES FOLDER "tests")
endif()
