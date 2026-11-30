set(HEADERS
    built_in_shader/billboard_text.h
    built_in_shader/fixed_color.h
    built_in_shader/phong.h
    built_in_shader/phong_shadow.hpp
    built_in_shader/phong_plus.h
    built_in_shader/light_clusterize.h
    built_in_shader/line_gen.h
    built_in_shader/pbr.h
    built_in_shader/shadow.h
    asset_mgr/scene.h
    asset_mgr/light_mgr.h
    asset_mgr/drawable_mgr.h
    concepts/camera.h
    concepts/curve.hpp
    concepts/line.h
    concepts/mesh.h
    concepts/point.h
    concepts/mesh_view.hpp
    font/font.hpp
    gui/gui.h
    gui/input.hpp
    gui/window_backend.hpp
    vp/feature.hpp
    vp/frame_axis.hpp
    vp/grid.hpp
    vp/vertex_picking.hpp
    vp/object_picking.hpp
    vp/viewport.hpp
    renderer/renderer.hpp
    renderer/forward.h
    renderer/forwardp.hpp
    utils/common.h
    utils/io.h
    utils/singleton.h
    utils/sizeable.hpp
    vk_ins/cmd_buf.h
    vk_ins/misc.h
    vk_ins/compute_shader.hpp
    #vk_ins/vkabstraction.h
    #vk_ins/shader_mgr.h
    vk_ins/shader_module_pack.hpp
    vk_ins/context.hpp)

set(SRCS
    asset_mgr/scene.cpp
    asset_mgr/light_mgr.cpp
    asset_mgr/drawable_mgr.cpp
    concepts/camera.cpp
    concepts/curve.cpp
    concepts/line.cpp
    concepts/mesh.cpp
    concepts/point.cpp
    concepts/mesh_view.cpp
    font/font.cpp
    vp/frame_axis.cpp
    vp/grid.cpp
    vp/vertex_picking.cpp
    vp/object_picking.cpp
    renderer/renderer.cpp
    renderer/forward.cpp
    renderer/forwardp.cpp
    vk_ins/cmd_buf.cpp
    vk_ins/misc.cpp
    vk_ins/compute_shader.cpp
    #vk_ins/vkabstraction.cpp
    #vk_ins/shader_mgr.cpp
    vk_ins/shader_module_pack.cpp
    vk_ins/context.cpp
    vk_ins/context_pipeline.cpp
    vk_ins/context_commands.cpp
    vk_ins/context_abuffer.cpp
    vk_ins/context_billboard.cpp
    vk_ins/context_resources.cpp
    vk_ins/context_cuda.cpp
    vk_ins/context_utils.cpp)

add_library(vkkk ${HEADERS} ${SRCS})
target_link_libraries(vkkk
    PUBLIC
        Vulkan::Vulkan
        fmt::fmt
        OpenImageIO::OpenImageIO
        assimp::assimp
        Freetype::Freetype
        ${SPIRV_CROSS_LIBRARIES})
if(TARGET glm::glm)
    target_link_libraries(vkkk PUBLIC glm::glm)
elseif(TARGET glm::glm-header-only)
    target_link_libraries(vkkk PUBLIC glm::glm-header-only)
endif()

if(VKKK_HAS_GLFW)
    target_sources(vkkk PRIVATE
        gui/glfw_backend.hpp
        gui/glfw_backend.cpp
        gui/gui.cpp
        ../thirdparty/imgui/imgui.cpp
        ../thirdparty/imgui/imgui_draw.cpp
        ../thirdparty/imgui/imgui_tables.cpp
        ../thirdparty/imgui/imgui_widgets.cpp
        ../thirdparty/imgui/backends/imgui_impl_glfw.cpp
        ../thirdparty/imgui/backends/imgui_impl_vulkan.cpp)
    target_link_libraries(vkkk PUBLIC glfw)
    target_compile_definitions(vkkk PUBLIC VKKK_HAS_GLFW=1)
endif()

if(VKKK_HAS_QT6)
    target_sources(vkkk PRIVATE gui/qt_backend.hpp gui/qt_backend.cpp)
    target_link_libraries(vkkk PUBLIC Qt6::Core Qt6::Gui Qt6::Widgets)
    target_compile_definitions(vkkk PUBLIC VKKK_HAS_QT6=1)
endif()

if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_link_libraries(vkkk PRIVATE ${SHADERC_DEBUG_LIBRARIES})
else()
    target_link_libraries(vkkk PRIVATE ${SHADERC_RELEASE_LIBRARIES})
endif()

#if(VKKK_BUILD_PYTHON_BINDINGS)
    #add_subdirectory(binding)
#endif()