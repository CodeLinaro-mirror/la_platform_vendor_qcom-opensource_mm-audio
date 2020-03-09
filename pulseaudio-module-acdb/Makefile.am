CONDITIONAL_LIBS   =
CONDITIONAL_CFLAGS =

CONDITIONAL_CFLAGS += -Wl,-rpath -Wl,$(modlibexecdir)

modlibexec_LTLIBRARIES = module-acdb.la

module_acdb_la_SOURCES = \
			module-acdb.c

configdir = $(sysconfdir)/pulse

EXTRA_DIST = $(config_DATA)



module_acdb_la_LDFLAGS = -module -avoid-version -Wl,--no-undefined,-ldl,-ljson-c

module_acdb_la_LIBADD = $(AM_LIBADD) $(CONDITIONAL_LIBS)              \
                        $(LIBPULSE_LIBS) $(PULSEDEVEL_LIBS)
module_acdb_la_CFLAGS = $(AM_CFLAGS) $(CONDITIONAL_CFLAGS)            \
                        $(LIBPULSE_CFLAGS) $(PULSEDEVEL_CFLAGS)

if ENABLE_ACDBSERVICE
module_acdb_la_CFLAGS += -DENABLE_ACDB_SERVICE
endif
