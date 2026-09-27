
NAME = RTL8139_reloc

PROJECTVERSION = 3.7
LANGUAGE = English

CLASSES = RTL8139.m

HFILES = RTL8139.h rtl8139_hw.h

OTHERSRCS = Makefile Makefile.preamble Makefile.postamble \
            Makefile.driver_preamble Load_Commands.sect

MAKEFILEDIR = /NextDeveloper/Makefiles/app
MAKEFILE = tool.make
SOURCEMODE = 444

LIBS =
DEBUG_LIBS = $(LIBS)
PROF_LIBS = $(LIBS)

-include Makefile.preamble

include $(MAKEFILEDIR)/$(MAKEFILE)

-include Makefile.postamble

-include Makefile.dependencies
