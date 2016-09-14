# This file is part of PulseAudio.
#
# PulseAudio is free software; you can redistribute it and/or modify
# it under the terms of the GNU Lesser General Public License as published by
# the Free Software Foundation; either version 2 of the License, or
# (at your option) any later version.
#
# PulseAudio is distributed in the hope that it will be useful, but
# WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
# General Public License for more details.
#
# You should have received a copy of the GNU Lesser General Public License
# along with PulseAudio; if not, see <http://www.gnu.org/licenses/>.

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

module_codec_control_la_LDFLAGS = -module -avoid-version -Wl,--no-undefined

module_codec_control_la_LIBADD = $(AM_LIBADD) $(CONDITIONAL_LIBS)              \
                                 $(LIBPULSE_LIBS) $(PULSEDEVEL_LIBS)

module_codec_control_la_CFLAGS = $(AM_CFLAGS) $(CONDITIONAL_CFLAGS)            \
                                 $(LIBPULSE_CFLAGS) $(PULSEDEVEL_CFLAGS)
