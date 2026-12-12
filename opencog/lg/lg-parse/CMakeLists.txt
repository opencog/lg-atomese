
INCLUDE_DIRECTORIES (
	${LINK_GRAMMAR_INCLUDE_DIRS}	# for LinkGrammar dictionary
	${CMAKE_BINARY_DIR}           # for the LG atom types
)

ADD_LIBRARY (lg-parse SHARED
	LGParseLink.cc
)

ADD_DEPENDENCIES (lg-parse lg_atom_types)

TARGET_LINK_LIBRARIES (lg-parse
	lg-dict-entry
	lg-types
	${ATOMSPACE_STORAGE_LIBRARIES}
	${ATOMSPACE_LIBRARIES}
	${LINK_GRAMMAR_LIBRARY}
)

INSTALL (TARGETS lg-parse
	EXPORT LGAtomeseTargets
	DESTINATION "${CMAKE_INSTALL_LIBDIR}/opencog"
)

INSTALL (FILES
	LGParseLink.h
	DESTINATION "include/opencog/lg/lg-parse"
)
