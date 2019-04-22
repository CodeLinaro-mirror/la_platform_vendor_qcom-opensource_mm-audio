# Makefile.am - Automake script for codec control module
CONDITIONAL_LIBS   =
CONDITIONAL_CFLAGS =

CONDITIONAL_CFLAGS += -Wl,-rpath -Wl,$(modlibexecdir)

modlibexec_LTLIBRARIES = module-codec-control.la

AM_CFLAGS = -I./inc/interface \
            -I./inc/internal

h_sources = inc/interface/audio_hal_plugin.h \
            inc/internal/module_codec_control.h

c_sources = src/module_codec_control.c

module_codec_control_la_SOURCES = $(c_sources) $(h_sources)

configdir = $(sysconfdir)/pulse

EXTRA_DIST = $(config_DATA)

module_codec_control_la_LDFLAGS = -module -avoid-version -Wl,--no-undefined -ldl

module_codec_control_la_LIBADD = $(AM_LIBADD) $(CONDITIONAL_LIBS)              \
                                 $(LIBPULSE_LIBS) $(PULSEDEVEL_LIBS)

module_codec_control_la_CFLAGS = $(AM_CFLAGS) $(CONDITIONAL_CFLAGS)            \
                                 $(LIBPULSE_CFLAGS) $(PULSEDEVEL_CFLAGS)
