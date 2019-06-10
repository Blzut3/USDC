cmake_minimum_required(VERSION 3.0)
project(usdc VERSION 1.7 LANGUAGES CXX)

include(GNUInstallDirs)
if(UNIX AND CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
	set(CMAKE_INSTALL_PREFIX "/usr" CACHE PATH "default install path" FORCE)
endif()

add_executable(usdc
	blocks.cpp
	compile.cpp
	main.cpp
	scanner.cpp
)

install(TARGETS usdc RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")
install(FILES docs/changelog DESTINATION "${CMAKE_INSTALL_DOCDIR}")
install(FILES docs/copyright DESTINATION "${CMAKE_INSTALL_DOCDIR}")

# Man page - Shpinx
if(NOT WIN32)
	find_package(Sphinx PATHS ${CMAKE_CURRENT_SOURCE_DIR}/cmake)

	if(SPHINX_FOUND)
		add_custom_command(
			OUTPUT man
			COMMAND sphinx::build -q -j auto -b man ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_CURRENT_BINARY_DIR}/man
			COMMAND ${CMAKE_COMMAND} -E touch ${CMAKE_CURRENT_BINARY_DIR}/man
			DEPENDS README.rst
			COMMENT "Generating man page"
			VERBATIM
		)
		add_custom_target(docs ALL DEPENDS man)

		install(FILES ${CMAKE_CURRENT_BINARY_DIR}/man/usdc.1 DESTINATION ${CMAKE_INSTALL_MANDIR}/man1)
	endif()
endif()

# CPack stuff
set(CPACK_GENERATOR "DEB")
set(CPACK_PACKAGE_CONTACT "First Last <example@localhost.localdomain>" CACHE STRING "Contact info for archive maintainer.")
set(CPACK_STRIP_FILES ON)
set(CPACK_INSTALL_DEFAULT_DIRECTORY_PERMISSIONS OWNER_READ OWNER_WRITE OWNER_EXECUTE GROUP_READ GROUP_EXECUTE WORLD_READ WORLD_EXECUTE)
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Best effort compiler for USDF scripts.")

set(CPACK_DEBIAN_FILE_NAME "DEB-DEFAULT")
set(CPACK_DEBIAN_PACKAGE_HOMEPAGE "https://bitowl.com/Universal_Strife_Dialog_Compiler")
set(CPACK_DEBIAN_PACKAGE_DESCRIPTION "${CPACK_PACKAGE_DESCRIPTION_SUMMARY}\n Converts Universal Strife Dialog Format scripts into binary data that is\n expected by vanilla Strife.")
set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
set(CPACK_DEBIAN_PACKAGE_CONTROL_STRICT_PERMISSION ON)
set(CPACK_DEBIAN_COMPRESSION_TYPE "xz")

if(NOT WIN32 AND NOT APPLE)
	# Lintian requires that man pages in deb packages are compressed.
	find_program(GZIP_BINARY NAMES gzip DOC "gzip program for man page compression.")
	if(GZIP_BINARY)
		install(CODE "execute_process(COMMAND \"${GZIP_BINARY}\" -fn9 \"\$ENV{DESTDIR}\${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_DOCDIR}/changelog\")")
		install(CODE "execute_process(COMMAND \"${GZIP_BINARY}\" -fn9 \"\$ENV{DESTDIR}\${CMAKE_INSTALL_PREFIX}/${CMAKE_INSTALL_MANDIR}/man1/usdc.1\")")
	endif()
endif()

include(CPack)
