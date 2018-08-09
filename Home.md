# This Makefile is for the percona-toolkit extension to perl.
#
# It was generated automatically by MakeMaker version
# 7.0401 (Revision: 70401) from the contents of
# Makefile.PL. Don't edit this file, edit Makefile.PL instead.
#
#       ANY CHANGES MADE HERE WILL BE LOST!
#
#   MakeMaker ARGV: ()
#

#   MakeMaker Parameters:

#     BUILD_REQUIRES => {  }
#     CONFIGURE_REQUIRES => {  }
#     EXE_FILES => [q[bin/pt-align], q[bin/pt-archiver], q[bin/pt-config-diff], q[bin/pt-deadlock-logger], q[bin/pt-diskstats], q[bin/pt-duplicate-key-checker], q[bin/pt-fifo-split], q[bin/pt-find], q[bin/pt-fingerprint], q[bin/pt-fk-error-logger], q[bin/pt-heartbeat], q[bin/pt-index-usage], q[bin/pt-ioprofile], q[bin/pt-kill], q[bin/pt-mext], q[bin/pt-mysql-summary], q[bin/pt-online-schema-change], q[bin/pt-pmp], q[bin/pt-query-digest], q[bin/pt-secure-collect], q[bin/pt-show-grants], q[bin/pt-sift], q[bin/pt-slave-delay], q[bin/pt-slave-find], q[bin/pt-slave-restart], q[bin/pt-stalk], q[bin/pt-summary], q[bin/pt-table-checksum], q[bin/pt-table-sync], q[bin/pt-table-usage], q[bin/pt-upgrade], q[bin/pt-variable-advisor], q[bin/pt-visual-explain]]
#     MAN1PODS => { bin/pt-align=>q[blib/man1/pt-align.1p], bin/pt-archiver=>q[blib/man1/pt-archiver.1p], bin/pt-config-diff=>q[blib/man1/pt-config-diff.1p], bin/pt-deadlock-logger=>q[blib/man1/pt-deadlock-logger.1p], bin/pt-diskstats=>q[blib/man1/pt-diskstats.1p], bin/pt-duplicate-key-checker=>q[blib/man1/pt-duplicate-key-checker.1p], bin/pt-fifo-split=>q[blib/man1/pt-fifo-split.1p], bin/pt-find=>q[blib/man1/pt-find.1p], bin/pt-fingerprint=>q[blib/man1/pt-fingerprint.1p], bin/pt-fk-error-logger=>q[blib/man1/pt-fk-error-logger.1p], bin/pt-heartbeat=>q[blib/man1/pt-heartbeat.1p], bin/pt-index-usage=>q[blib/man1/pt-index-usage.1p], bin/pt-ioprofile=>q[blib/man1/pt-ioprofile.1p], bin/pt-kill=>q[blib/man1/pt-kill.1p], bin/pt-mext=>q[blib/man1/pt-mext.1p], bin/pt-mysql-summary=>q[blib/man1/pt-mysql-summary.1p], bin/pt-online-schema-change=>q[blib/man1/pt-online-schema-change.1p], bin/pt-pmp=>q[blib/man1/pt-pmp.1p], bin/pt-query-digest=>q[blib/man1/pt-query-digest.1p], bin/pt-secure-collect=>q[blib/man1/pt-secure-collect.1p], bin/pt-show-grants=>q[blib/man1/pt-show-grants.1p], bin/pt-sift=>q[blib/man1/pt-sift.1p], bin/pt-slave-delay=>q[blib/man1/pt-slave-delay.1p], bin/pt-slave-find=>q[blib/man1/pt-slave-find.1p], bin/pt-slave-restart=>q[blib/man1/pt-slave-restart.1p], bin/pt-stalk=>q[blib/man1/pt-stalk.1p], bin/pt-summary=>q[blib/man1/pt-summary.1p], bin/pt-table-checksum=>q[blib/man1/pt-table-checksum.1p], bin/pt-table-sync=>q[blib/man1/pt-table-sync.1p], bin/pt-table-usage=>q[blib/man1/pt-table-usage.1p], bin/pt-upgrade=>q[blib/man1/pt-upgrade.1p], bin/pt-variable-advisor=>q[blib/man1/pt-variable-advisor.1p], bin/pt-visual-explain=>q[blib/man1/pt-visual-explain.1p], docs/percona-toolkit.pod=>q[blib/man1/percona-toolkit.1p] }
#     MAN3PODS => {  }
#     NAME => q[percona-toolkit]
#     PREREQ_PM => { DBD::mysql=>q[3], DBI=>q[1.46] }
#     TEST_REQUIRES => {  }
#     VERSION => q[3.0.11]

# --- MakeMaker post_initialize section:


# --- MakeMaker const_config section:

# These definitions are from config.sh (via /usr/lib/s390x-linux-gnu/perl/5.22/Config.pm).
# They may have been overridden via Makefile.PL or on the command line.
AR = ar
CC = s390x-linux-gnu-gcc
CCCDLFLAGS = -fPIC
CCDLFLAGS = -Wl,-E
DLEXT = so
DLSRC = dl_dlopen.xs
EXE_EXT =
FULL_AR = /usr/bin/ar
LD = s390x-linux-gnu-gcc
LDDLFLAGS = -shared -L/usr/local/lib -fstack-protector-strong
LDFLAGS =  -fstack-protector-strong -L/usr/local/lib
LIBC = libc-2.23.so
LIB_EXT = .a
OBJ_EXT = .o
OSNAME = linux
OSVERS = 3.16.0
RANLIB = :
SITELIBEXP = /usr/local/share/perl/5.22.1
SITEARCHEXP = /usr/local/lib/s390x-linux-gnu/perl/5.22.1
SO = so
VENDORARCHEXP = /usr/lib/s390x-linux-gnu/perl5/5.22
VENDORLIBEXP = /usr/share/perl5


# --- MakeMaker constants section:
AR_STATIC_ARGS = cr
DIRFILESEP = /
DFSEP = $(DIRFILESEP)
NAME = percona-toolkit
NAME_SYM = percona_toolkit
VERSION = 3.0.11
VERSION_MACRO = VERSION
VERSION_SYM = 3_0_11
DEFINE_VERSION = -D$(VERSION_MACRO)=\"$(VERSION)\"
XS_VERSION = 3.0.11
XS_VERSION_MACRO = XS_VERSION
XS_DEFINE_VERSION = -D$(XS_VERSION_MACRO)=\"$(XS_VERSION)\"
INST_ARCHLIB = blib/arch
INST_SCRIPT = blib/script
INST_BIN = blib/bin
INST_LIB = blib/lib
INST_MAN1DIR = blib/man1
INST_MAN3DIR = blib/man3
MAN1EXT = 1p
MAN3EXT = 3pm
INSTALLDIRS = site
DESTDIR =
PREFIX = $(SITEPREFIX)
PERLPREFIX = /usr
SITEPREFIX = /usr/local
VENDORPREFIX = /usr
INSTALLPRIVLIB = /usr/share/perl/5.22
DESTINSTALLPRIVLIB = $(DESTDIR)$(INSTALLPRIVLIB)
INSTALLSITELIB = /usr/local/share/perl/5.22.1
DESTINSTALLSITELIB = $(DESTDIR)$(INSTALLSITELIB)
INSTALLVENDORLIB = /usr/share/perl5
DESTINSTALLVENDORLIB = $(DESTDIR)$(INSTALLVENDORLIB)
INSTALLARCHLIB = /usr/lib/s390x-linux-gnu/perl/5.22
DESTINSTALLARCHLIB = $(DESTDIR)$(INSTALLARCHLIB)
INSTALLSITEARCH = /usr/local/lib/s390x-linux-gnu/perl/5.22.1
DESTINSTALLSITEARCH = $(DESTDIR)$(INSTALLSITEARCH)
INSTALLVENDORARCH = /usr/lib/s390x-linux-gnu/perl5/5.22
DESTINSTALLVENDORARCH = $(DESTDIR)$(INSTALLVENDORARCH)
INSTALLBIN = /usr/bin
DESTINSTALLBIN = $(DESTDIR)$(INSTALLBIN)
INSTALLSITEBIN = /usr/local/bin
DESTINSTALLSITEBIN = $(DESTDIR)$(INSTALLSITEBIN)
INSTALLVENDORBIN = /usr/bin
DESTINSTALLVENDORBIN = $(DESTDIR)$(INSTALLVENDORBIN)
INSTALLSCRIPT = /usr/bin
DESTINSTALLSCRIPT = $(DESTDIR)$(INSTALLSCRIPT)
INSTALLSITESCRIPT = /usr/local/bin
DESTINSTALLSITESCRIPT = $(DESTDIR)$(INSTALLSITESCRIPT)
INSTALLVENDORSCRIPT = /usr/bin
DESTINSTALLVENDORSCRIPT = $(DESTDIR)$(INSTALLVENDORSCRIPT)
INSTALLMAN1DIR = /usr/share/man/man1
DESTINSTALLMAN1DIR = $(DESTDIR)$(INSTALLMAN1DIR)
INSTALLSITEMAN1DIR = /usr/local/man/man1
DESTINSTALLSITEMAN1DIR = $(DESTDIR)$(INSTALLSITEMAN1DIR)
INSTALLVENDORMAN1DIR = /usr/share/man/man1
DESTINSTALLVENDORMAN1DIR = $(DESTDIR)$(INSTALLVENDORMAN1DIR)
INSTALLMAN3DIR = /usr/share/man/man3
DESTINSTALLMAN3DIR = $(DESTDIR)$(INSTALLMAN3DIR)
INSTALLSITEMAN3DIR = /usr/local/man/man3
DESTINSTALLSITEMAN3DIR = $(DESTDIR)$(INSTALLSITEMAN3DIR)
INSTALLVENDORMAN3DIR = /usr/share/man/man3
DESTINSTALLVENDORMAN3DIR = $(DESTDIR)$(INSTALLVENDORMAN3DIR)
PERL_LIB = /usr/share/perl/5.22
PERL_ARCHLIB = /usr/lib/s390x-linux-gnu/perl/5.22
PERL_ARCHLIBDEP = /usr/lib/s390x-linux-gnu/perl/5.22
LIBPERL_A = libperl.a
FIRST_MAKEFILE = Makefile
MAKEFILE_OLD = Makefile.old
MAKE_APERL_FILE = Makefile.aperl
PERLMAINCC = $(CC)
PERL_INC = /usr/lib/s390x-linux-gnu/perl/5.22/CORE
PERL_INCDEP = /usr/lib/s390x-linux-gnu/perl/5.22/CORE
PERL = "/usr/bin/perl"
FULLPERL = "/usr/bin/perl"
ABSPERL = $(PERL)
PERLRUN = $(PERL)
FULLPERLRUN = $(FULLPERL)
ABSPERLRUN = $(ABSPERL)
PERLRUNINST = $(PERLRUN) "-I$(INST_ARCHLIB)" "-I$(INST_LIB)"
FULLPERLRUNINST = $(FULLPERLRUN) "-I$(INST_ARCHLIB)" "-I$(INST_LIB)"
ABSPERLRUNINST = $(ABSPERLRUN) "-I$(INST_ARCHLIB)" "-I$(INST_LIB)"
PERL_CORE = 0
PERM_DIR = 755
PERM_RW = 644
PERM_RWX = 755

MAKEMAKER   = /usr/share/perl/5.22/ExtUtils/MakeMaker.pm
MM_VERSION  = 7.0401
MM_REVISION = 70401

# FULLEXT = Pathname for extension directory (eg Foo/Bar/Oracle).
# BASEEXT = Basename part of FULLEXT. May be just equal FULLEXT. (eg Oracle)
# PARENT_NAME = NAME without BASEEXT and no trailing :: (eg Foo::Bar)
# DLBASE  = Basename part of dynamic library. May be just equal BASEEXT.
MAKE = make
FULLEXT = percona-toolkit
BASEEXT = toolkit
PARENT_NAME =
DLBASE = $(BASEEXT)
VERSION_FROM =
OBJECT =
LDFROM = $(OBJECT)
LINKTYPE = dynamic
BOOTDEP =

# Handy lists of source code files:
XS_FILES =
C_FILES  =
O_FILES  =
H_FILES  =
MAN1PODS = bin/pt-align \
        bin/pt-archiver \
        bin/pt-config-diff \
        bin/pt-deadlock-logger \
        bin/pt-diskstats \
        bin/pt-duplicate-key-checker \
        bin/pt-fifo-split \
        bin/pt-find \
        bin/pt-fingerprint \
        bin/pt-fk-error-logger \
        bin/pt-heartbeat \
        bin/pt-index-usage \
        bin/pt-ioprofile \
        bin/pt-kill \
        bin/pt-mext \
        bin/pt-mysql-summary \
        bin/pt-online-schema-change \
        bin/pt-pmp \
        bin/pt-query-digest \
        bin/pt-secure-collect \
        bin/pt-show-grants \
        bin/pt-sift \
        bin/pt-slave-delay \
        bin/pt-slave-find \
        bin/pt-slave-restart \
        bin/pt-stalk \
        bin/pt-summary \
        bin/pt-table-checksum \
        bin/pt-table-sync \
        bin/pt-table-usage \
        bin/pt-upgrade \
        bin/pt-variable-advisor \
        bin/pt-visual-explain \
        docs/percona-toolkit.pod
MAN3PODS =

# Where is the Config information that we are using/depend on
CONFIGDEP = $(PERL_ARCHLIBDEP)$(DFSEP)Config.pm $(PERL_INCDEP)$(DFSEP)config.h

# Where to build things
INST_LIBDIR      = $(INST_LIB)
INST_ARCHLIBDIR  = $(INST_ARCHLIB)

INST_AUTODIR     = $(INST_LIB)/auto/$(FULLEXT)
INST_ARCHAUTODIR = $(INST_ARCHLIB)/auto/$(FULLEXT)

INST_STATIC      =
INST_DYNAMIC     =
INST_BOOT        =

# Extra linker info
EXPORT_LIST        =
PERL_ARCHIVE       =
PERL_ARCHIVEDEP    =
PERL_ARCHIVE_AFTER =


TO_INST_PM = lib/Advisor.pm \
        lib/AdvisorRules.pm \
        lib/BinaryLogParser.pm \
        lib/ChangeHandler.pm \
        lib/CleanupTask.pm \
        lib/CompareQueryTimes.pm \
        lib/CompareResults.pm \
        lib/CompareWarnings.pm \
        lib/CopyRowsInsertSelect.pm \
        lib/Cxn.pm \
        lib/DSNParser.pm \
        lib/Daemon.pm \
        lib/Diskstats.pm \
        lib/DiskstatsGroupByAll.pm \
        lib/DiskstatsGroupByDisk.pm \
        lib/DiskstatsGroupBySample.pm \
        lib/DiskstatsMenu.pm \
        lib/DuplicateKeyFinder.pm \
        lib/EventAggregator.pm \
        lib/EventExecutor.pm \
        lib/EventTimeline.pm \
        lib/ExecutionThrottler.pm \
        lib/ExplainAnalyzer.pm \
        lib/FakeSth.pm \
        lib/FileIterator.pm \
        lib/FlowControlWaiter.pm \
        lib/GeneralLogParser.pm \
        lib/HTTP/Micro.pm \
        lib/IndexLength.pm \
        lib/IndexUsage.pm \
        lib/JSONReportFormatter.pm \
        lib/KeySize.pm \
        lib/Lmo.pm \
        lib/Lmo/Meta.pm \
        lib/Lmo/Object.pm \
        lib/Lmo/Role.pm \
        lib/Lmo/Types.pm \
        lib/Lmo/Utils.pm \
        lib/MasterSlave.pm \
        lib/MockSth.pm \
        lib/MockSync.pm \
        lib/MockSyncStream.pm \
        lib/MySQLConfig.pm \
        lib/MySQLConfigComparer.pm \
        lib/MySQLProtocolParser.pm \
        lib/MySQLStatusWaiter.pm \
        lib/NibbleIterator.pm \
        lib/OobNibbleIterator.pm \
        lib/OptionParser.pm \
        lib/Outfile.pm \
        lib/Percona/Test.pm \
        lib/Percona/Toolkit.pm \
        lib/Percona/XtraDB/Cluster.pm \
        lib/PerconaTest.pm \
        lib/Pipeline.pm \
        lib/PodParser.pm \
        lib/Processlist.pm \
        lib/Progress.pm \
        lib/ProtocolParser.pm \
        lib/QueryHistory.pm \
        lib/QueryIterator.pm \
        lib/QueryParser.pm \
        lib/QueryReportFormatter.pm \
        lib/QueryReview.pm \
        lib/QueryRewriter.pm \
        lib/Quoter.pm \
        lib/RawLogParser.pm \
        lib/ReadKeyMini.pm \
        lib/ReplicaLagWaiter.pm \
        lib/ReportFormatter.pm \
        lib/ResultIterator.pm \
        lib/ResultWriter.pm \
        lib/Retry.pm \
        lib/RowChecksum.pm \
        lib/RowDiff.pm \
        lib/Runtime.pm \
        lib/SQLParser.pm \
        lib/Safeguards.pm \
        lib/Sandbox.pm \
        lib/Schema.pm \
        lib/SchemaIterator.pm \
        lib/SimpleTCPDumpParser.pm \
        lib/SlowLogParser.pm \
        lib/SlowLogWriter.pm \
        lib/SqlModes.pm \
        lib/TCPRequestAggregator.pm \
        lib/TableChecksum.pm \
        lib/TableChunker.pm \
        lib/TableNibbler.pm \
        lib/TableParser.pm \
        lib/TableSyncChunk.pm \
        lib/TableSyncGroupBy.pm \
        lib/TableSyncNibble.pm \
        lib/TableSyncStream.pm \
        lib/TableSyncer.pm \
        lib/TableUsage.pm \
        lib/TcpdumpParser.pm \
        lib/TextResultSetParser.pm \
        lib/Transformers.pm \
        lib/UpgradeResults.pm \
        lib/VariableAdvisorRules.pm \
        lib/VersionCheck.pm \
        lib/VersionCompare.pm \
        lib/VersionParser.pm \
        lib/WeightedAvgRate.pm \
        lib/bash/alt_cmds.sh \
        lib/bash/collect.sh \
        lib/bash/collect_mysql_info.sh \
        lib/bash/collect_system_info.sh \
        lib/bash/daemon.sh \
        lib/bash/log_warn_die.sh \
        lib/bash/mysql_options.sh \
        lib/bash/parse_options.sh \
        lib/bash/report_formatting.sh \
        lib/bash/report_mysql_info.sh \
        lib/bash/report_system_info.sh \
        lib/bash/safeguards.sh \
        lib/bash/subshell.sh \
        lib/bash/summary_common.sh \
        lib/bash/tmpdir.sh

PM_TO_BLIB = lib/Advisor.pm \
        blib/lib/Advisor.pm \
        lib/AdvisorRules.pm \
        blib/lib/AdvisorRules.pm \
        lib/BinaryLogParser.pm \
        blib/lib/BinaryLogParser.pm \
        lib/ChangeHandler.pm \
        blib/lib/ChangeHandler.pm \
        lib/CleanupTask.pm \
        blib/lib/CleanupTask.pm \
        lib/CompareQueryTimes.pm \
        blib/lib/CompareQueryTimes.pm \
        lib/CompareResults.pm \
        blib/lib/CompareResults.pm \
        lib/CompareWarnings.pm \
        blib/lib/CompareWarnings.pm \
        lib/CopyRowsInsertSelect.pm \
        blib/lib/CopyRowsInsertSelect.pm \
        lib/Cxn.pm \
        blib/lib/Cxn.pm \
        lib/DSNParser.pm \
        blib/lib/DSNParser.pm \
        lib/Daemon.pm \
        blib/lib/Daemon.pm \
        lib/Diskstats.pm \
        blib/lib/Diskstats.pm \
        lib/DiskstatsGroupByAll.pm \
        blib/lib/DiskstatsGroupByAll.pm \
        lib/DiskstatsGroupByDisk.pm \
        blib/lib/DiskstatsGroupByDisk.pm \
        lib/DiskstatsGroupBySample.pm \
        blib/lib/DiskstatsGroupBySample.pm \
        lib/DiskstatsMenu.pm \
        blib/lib/DiskstatsMenu.pm \
        lib/DuplicateKeyFinder.pm \
        blib/lib/DuplicateKeyFinder.pm \
        lib/EventAggregator.pm \
        blib/lib/EventAggregator.pm \
        lib/EventExecutor.pm \
        blib/lib/EventExecutor.pm \
        lib/EventTimeline.pm \
        blib/lib/EventTimeline.pm \
        lib/ExecutionThrottler.pm \
        blib/lib/ExecutionThrottler.pm \
        lib/ExplainAnalyzer.pm \
        blib/lib/ExplainAnalyzer.pm \
        lib/FakeSth.pm \
        blib/lib/FakeSth.pm \
        lib/FileIterator.pm \
        blib/lib/FileIterator.pm \
        lib/FlowControlWaiter.pm \
        blib/lib/FlowControlWaiter.pm \
        lib/GeneralLogParser.pm \
        blib/lib/GeneralLogParser.pm \
        lib/HTTP/Micro.pm \
        blib/lib/HTTP/Micro.pm \
        lib/IndexLength.pm \
        blib/lib/IndexLength.pm \
        lib/IndexUsage.pm \
        blib/lib/IndexUsage.pm \
        lib/JSONReportFormatter.pm \
        blib/lib/JSONReportFormatter.pm \
        lib/KeySize.pm \
        blib/lib/KeySize.pm \
        lib/Lmo.pm \
        blib/lib/Lmo.pm \
        lib/Lmo/Meta.pm \
        blib/lib/Lmo/Meta.pm \
        lib/Lmo/Object.pm \
        blib/lib/Lmo/Object.pm \
        lib/Lmo/Role.pm \
        blib/lib/Lmo/Role.pm \
        lib/Lmo/Types.pm \
        blib/lib/Lmo/Types.pm \
        lib/Lmo/Utils.pm \
        blib/lib/Lmo/Utils.pm \
        lib/MasterSlave.pm \
        blib/lib/MasterSlave.pm \
        lib/MockSth.pm \
        blib/lib/MockSth.pm \
        lib/MockSync.pm \
        blib/lib/MockSync.pm \
        lib/MockSyncStream.pm \
        blib/lib/MockSyncStream.pm \
        lib/MySQLConfig.pm \
        blib/lib/MySQLConfig.pm \
        lib/MySQLConfigComparer.pm \
        blib/lib/MySQLConfigComparer.pm \
        lib/MySQLProtocolParser.pm \
        blib/lib/MySQLProtocolParser.pm \
        lib/MySQLStatusWaiter.pm \
        blib/lib/MySQLStatusWaiter.pm \
        lib/NibbleIterator.pm \
        blib/lib/NibbleIterator.pm \
        lib/OobNibbleIterator.pm \
        blib/lib/OobNibbleIterator.pm \
        lib/OptionParser.pm \
        blib/lib/OptionParser.pm \
        lib/Outfile.pm \
        blib/lib/Outfile.pm \
        lib/Percona/Test.pm \
        blib/lib/Percona/Test.pm \
        lib/Percona/Toolkit.pm \
        blib/lib/Percona/Toolkit.pm \
        lib/Percona/XtraDB/Cluster.pm \
        blib/lib/Percona/XtraDB/Cluster.pm \
        lib/PerconaTest.pm \
        blib/lib/PerconaTest.pm \
        lib/Pipeline.pm \
        blib/lib/Pipeline.pm \
        lib/PodParser.pm \
        blib/lib/PodParser.pm \
        lib/Processlist.pm \
        blib/lib/Processlist.pm \
        lib/Progress.pm \
        blib/lib/Progress.pm \
        lib/ProtocolParser.pm \
        blib/lib/ProtocolParser.pm \
        lib/QueryHistory.pm \
        blib/lib/QueryHistory.pm \
        lib/QueryIterator.pm \
        blib/lib/QueryIterator.pm \
        lib/QueryParser.pm \
        blib/lib/QueryParser.pm \
        lib/QueryReportFormatter.pm \
        blib/lib/QueryReportFormatter.pm \
        lib/QueryReview.pm \
        blib/lib/QueryReview.pm \
        lib/QueryRewriter.pm \
        blib/lib/QueryRewriter.pm \
        lib/Quoter.pm \
        blib/lib/Quoter.pm \
        lib/RawLogParser.pm \
        blib/lib/RawLogParser.pm \
        lib/ReadKeyMini.pm \
        blib/lib/ReadKeyMini.pm \
        lib/ReplicaLagWaiter.pm \
        blib/lib/ReplicaLagWaiter.pm \
        lib/ReportFormatter.pm \
        blib/lib/ReportFormatter.pm \
        lib/ResultIterator.pm \
        blib/lib/ResultIterator.pm \
        lib/ResultWriter.pm \
        blib/lib/ResultWriter.pm \
        lib/Retry.pm \
        blib/lib/Retry.pm \
        lib/RowChecksum.pm \
        blib/lib/RowChecksum.pm \
        lib/RowDiff.pm \
        blib/lib/RowDiff.pm \
        lib/Runtime.pm \
        blib/lib/Runtime.pm \
        lib/SQLParser.pm \
        blib/lib/SQLParser.pm \
        lib/Safeguards.pm \
        blib/lib/Safeguards.pm \
        lib/Sandbox.pm \
        blib/lib/Sandbox.pm \
        lib/Schema.pm \
        blib/lib/Schema.pm \
        lib/SchemaIterator.pm \
        blib/lib/SchemaIterator.pm \
        lib/SimpleTCPDumpParser.pm \
        blib/lib/SimpleTCPDumpParser.pm \
        lib/SlowLogParser.pm \
        blib/lib/SlowLogParser.pm \
        lib/SlowLogWriter.pm \
        blib/lib/SlowLogWriter.pm \
        lib/SqlModes.pm \
        blib/lib/SqlModes.pm \
        lib/TCPRequestAggregator.pm \
        blib/lib/TCPRequestAggregator.pm \
        lib/TableChecksum.pm \
        blib/lib/TableChecksum.pm \
        lib/TableChunker.pm \
        blib/lib/TableChunker.pm \
        lib/TableNibbler.pm \
        blib/lib/TableNibbler.pm \
        lib/TableParser.pm \
        blib/lib/TableParser.pm \
        lib/TableSyncChunk.pm \
        blib/lib/TableSyncChunk.pm \
        lib/TableSyncGroupBy.pm \
        blib/lib/TableSyncGroupBy.pm \
        lib/TableSyncNibble.pm \
        blib/lib/TableSyncNibble.pm \
        lib/TableSyncStream.pm \
        blib/lib/TableSyncStream.pm \
        lib/TableSyncer.pm \
        blib/lib/TableSyncer.pm \
        lib/TableUsage.pm \
        blib/lib/TableUsage.pm \
        lib/TcpdumpParser.pm \
        blib/lib/TcpdumpParser.pm \
        lib/TextResultSetParser.pm \
        blib/lib/TextResultSetParser.pm \
        lib/Transformers.pm \
        blib/lib/Transformers.pm \
        lib/UpgradeResults.pm \
        blib/lib/UpgradeResults.pm \
        lib/VariableAdvisorRules.pm \
        blib/lib/VariableAdvisorRules.pm \
        lib/VersionCheck.pm \
        blib/lib/VersionCheck.pm \
        lib/VersionCompare.pm \
        blib/lib/VersionCompare.pm \
        lib/VersionParser.pm \
        blib/lib/VersionParser.pm \
        lib/WeightedAvgRate.pm \
        blib/lib/WeightedAvgRate.pm \
        lib/bash/alt_cmds.sh \
        blib/lib/bash/alt_cmds.sh \
        lib/bash/collect.sh \
        blib/lib/bash/collect.sh \
        lib/bash/collect_mysql_info.sh \
        blib/lib/bash/collect_mysql_info.sh \
        lib/bash/collect_system_info.sh \
        blib/lib/bash/collect_system_info.sh \
        lib/bash/daemon.sh \
        blib/lib/bash/daemon.sh \
        lib/bash/log_warn_die.sh \
        blib/lib/bash/log_warn_die.sh \
        lib/bash/mysql_options.sh \
        blib/lib/bash/mysql_options.sh \
        lib/bash/parse_options.sh \
        blib/lib/bash/parse_options.sh \
        lib/bash/report_formatting.sh \
        blib/lib/bash/report_formatting.sh \
        lib/bash/report_mysql_info.sh \
        blib/lib/bash/report_mysql_info.sh \
        lib/bash/report_system_info.sh \
        blib/lib/bash/report_system_info.sh \
        lib/bash/safeguards.sh \
        blib/lib/bash/safeguards.sh \
        lib/bash/subshell.sh \
        blib/lib/bash/subshell.sh \
        lib/bash/summary_common.sh \
        blib/lib/bash/summary_common.sh \
        lib/bash/tmpdir.sh \
        blib/lib/bash/tmpdir.sh


# --- MakeMaker platform_constants section:
MM_Unix_VERSION = 7.0401
PERL_MALLOC_DEF = -DPERL_EXTMALLOC_DEF -Dmalloc=Perl_malloc -Dfree=Perl_mfree -Drealloc=Perl_realloc -Dcalloc=Perl_calloc


# --- MakeMaker tool_autosplit section:
# Usage: $(AUTOSPLITFILE) FileToSplit AutoDirToSplitInto
AUTOSPLITFILE = $(ABSPERLRUN)  -e 'use AutoSplit;  autosplit($$$$ARGV[0], $$$$ARGV[1], 0, 1, 1)' --



# --- MakeMaker tool_xsubpp section:


# --- MakeMaker tools_other section:
SHELL = /bin/sh
CHMOD = chmod
CP = cp
MV = mv
NOOP = $(TRUE)
NOECHO = @
RM_F = rm -f
RM_RF = rm -rf
TEST_F = test -f
TOUCH = touch
UMASK_NULL = umask 0
DEV_NULL = > /dev/null 2>&1
MKPATH = $(ABSPERLRUN) -MExtUtils::Command -e 'mkpath' --
EQUALIZE_TIMESTAMP = $(ABSPERLRUN) -MExtUtils::Command -e 'eqtime' --
FALSE = false
TRUE = true
ECHO = echo
ECHO_N = echo -n
UNINST = 0
VERBINST = 0
MOD_INSTALL = $(ABSPERLRUN) -MExtUtils::Install -e 'install([ from_to => {@ARGV}, verbose => '\''$(VERBINST)'\'', uninstall_shadows => '\''$(UNINST)'\'', dir_mode => '\''$(PERM_DIR)'\'' ]);' --
DOC_INSTALL = $(ABSPERLRUN) -MExtUtils::Command::MM -e 'perllocal_install' --
UNINSTALL = $(ABSPERLRUN) -MExtUtils::Command::MM -e 'uninstall' --
WARN_IF_OLD_PACKLIST = $(ABSPERLRUN) -MExtUtils::Command::MM -e 'warn_if_old_packlist' --
MACROSTART =
MACROEND =
USEMAKEFILE = -f
FIXIN = $(ABSPERLRUN) -MExtUtils::MY -e 'MY->fixin(shift)' --
CP_NONEMPTY = $(ABSPERLRUN) -MExtUtils::Command::MM -e 'cp_nonempty' --


# --- MakeMaker makemakerdflt section:
makemakerdflt : all
        $(NOECHO) $(NOOP)


# --- MakeMaker dist section:
TAR = tar
TARFLAGS = cvf
ZIP = zip
ZIPFLAGS = -r
COMPRESS = gzip --best
SUFFIX = .gz
SHAR = shar
PREOP = $(NOECHO) $(NOOP)
POSTOP = $(NOECHO) $(NOOP)
TO_UNIX = $(NOECHO) $(NOOP)
CI = ci -u
RCS_LABEL = rcs -Nv$(VERSION_SYM): -q
DIST_CP = best
DIST_DEFAULT = tardist
DISTNAME = percona-toolkit
DISTVNAME = percona-toolkit-3.0.11


# --- MakeMaker macro section:


# --- MakeMaker depend section:


# --- MakeMaker cflags section:


# --- MakeMaker const_loadlibs section:


# --- MakeMaker const_cccmd section:


# --- MakeMaker post_constants section:


# --- MakeMaker pasthru section:

PASTHRU = LIBPERL_A="$(LIBPERL_A)"\
        LINKTYPE="$(LINKTYPE)"\
        LD="$(LD)"\
        PREFIX="$(PREFIX)"


# --- MakeMaker special_targets section:
.SUFFIXES : .xs .c .C .cpp .i .s .cxx .cc $(OBJ_EXT)

.PHONY: all config static dynamic test linkext manifest blibdirs clean realclean disttest distdir



# --- MakeMaker c_o section:


# --- MakeMaker xs_c section:


# --- MakeMaker xs_o section:


# --- MakeMaker top_targets section:
all :: pure_all manifypods
        $(NOECHO) $(NOOP)


pure_all :: config pm_to_blib subdirs linkext
        $(NOECHO) $(NOOP)

subdirs :: $(MYEXTLIB)
        $(NOECHO) $(NOOP)

config :: $(FIRST_MAKEFILE) blibdirs
        $(NOECHO) $(NOOP)

help :
        perldoc ExtUtils::MakeMaker


# --- MakeMaker blibdirs section:
blibdirs : $(INST_LIBDIR)$(DFSEP).exists $(INST_ARCHLIB)$(DFSEP).exists $(INST_AUTODIR)$(DFSEP).exists $(INST_ARCHAUTODIR)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists $(INST_SCRIPT)$(DFSEP).exists $(INST_MAN1DIR)$(DFSEP).exists $(INST_MAN3DIR)$(DFSEP).exists
        $(NOECHO) $(NOOP)

# Backwards compat with 6.18 through 6.25
blibdirs.ts : blibdirs
        $(NOECHO) $(NOOP)

$(INST_LIBDIR)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_LIBDIR)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_LIBDIR)
        $(NOECHO) $(TOUCH) $(INST_LIBDIR)$(DFSEP).exists

$(INST_ARCHLIB)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_ARCHLIB)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_ARCHLIB)
        $(NOECHO) $(TOUCH) $(INST_ARCHLIB)$(DFSEP).exists

$(INST_AUTODIR)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_AUTODIR)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_AUTODIR)
        $(NOECHO) $(TOUCH) $(INST_AUTODIR)$(DFSEP).exists

$(INST_ARCHAUTODIR)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_ARCHAUTODIR)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_ARCHAUTODIR)
        $(NOECHO) $(TOUCH) $(INST_ARCHAUTODIR)$(DFSEP).exists

$(INST_BIN)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_BIN)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_BIN)
        $(NOECHO) $(TOUCH) $(INST_BIN)$(DFSEP).exists

$(INST_SCRIPT)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_SCRIPT)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_SCRIPT)
        $(NOECHO) $(TOUCH) $(INST_SCRIPT)$(DFSEP).exists

$(INST_MAN1DIR)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_MAN1DIR)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_MAN1DIR)
        $(NOECHO) $(TOUCH) $(INST_MAN1DIR)$(DFSEP).exists

$(INST_MAN3DIR)$(DFSEP).exists :: Makefile.PL
        $(NOECHO) $(MKPATH) $(INST_MAN3DIR)
        $(NOECHO) $(CHMOD) $(PERM_DIR) $(INST_MAN3DIR)
        $(NOECHO) $(TOUCH) $(INST_MAN3DIR)$(DFSEP).exists



# --- MakeMaker linkext section:

linkext :: $(LINKTYPE)
        $(NOECHO) $(NOOP)


# --- MakeMaker dlsyms section:


# --- MakeMaker dynamic_bs section:

BOOTSTRAP =


# --- MakeMaker dynamic section:

dynamic :: $(FIRST_MAKEFILE) $(BOOTSTRAP) $(INST_DYNAMIC)
        $(NOECHO) $(NOOP)


# --- MakeMaker dynamic_lib section:


# --- MakeMaker static section:

## $(INST_PM) has been moved to the all: target.
## It remains here for awhile to allow for old usage: "make static"
static :: $(FIRST_MAKEFILE) $(INST_STATIC)
        $(NOECHO) $(NOOP)


# --- MakeMaker static_lib section:


# --- MakeMaker manifypods section:

POD2MAN_EXE = $(PERLRUN) "-MExtUtils::Command::MM" -e pod2man "--"
POD2MAN = $(POD2MAN_EXE)


manifypods : pure_all  \
        bin/pt-align \
        bin/pt-archiver \
        bin/pt-config-diff \
        bin/pt-deadlock-logger \
        bin/pt-diskstats \
        bin/pt-duplicate-key-checker \
        bin/pt-fifo-split \
        bin/pt-find \
        bin/pt-fingerprint \
        bin/pt-fk-error-logger \
        bin/pt-heartbeat \
        bin/pt-index-usage \
        bin/pt-ioprofile \
        bin/pt-kill \
        bin/pt-mext \
        bin/pt-mysql-summary \
        bin/pt-online-schema-change \
        bin/pt-pmp \
        bin/pt-query-digest \
        bin/pt-secure-collect \
        bin/pt-show-grants \
        bin/pt-sift \
        bin/pt-slave-delay \
        bin/pt-slave-find \
        bin/pt-slave-restart \
        bin/pt-stalk \
        bin/pt-summary \
        bin/pt-table-checksum \
        bin/pt-table-sync \
        bin/pt-table-usage \
        bin/pt-upgrade \
        bin/pt-variable-advisor \
        bin/pt-visual-explain \
        docs/percona-toolkit.pod
        $(NOECHO) $(POD2MAN) --section=$(MAN1EXT) --perm_rw=$(PERM_RW) -u \
          bin/pt-align blib/man1/pt-align.1p \
          bin/pt-archiver blib/man1/pt-archiver.1p \
          bin/pt-config-diff blib/man1/pt-config-diff.1p \
          bin/pt-deadlock-logger blib/man1/pt-deadlock-logger.1p \
          bin/pt-diskstats blib/man1/pt-diskstats.1p \
          bin/pt-duplicate-key-checker blib/man1/pt-duplicate-key-checker.1p \
          bin/pt-fifo-split blib/man1/pt-fifo-split.1p \
          bin/pt-find blib/man1/pt-find.1p \
          bin/pt-fingerprint blib/man1/pt-fingerprint.1p \
          bin/pt-fk-error-logger blib/man1/pt-fk-error-logger.1p \
          bin/pt-heartbeat blib/man1/pt-heartbeat.1p \
          bin/pt-index-usage blib/man1/pt-index-usage.1p \
          bin/pt-ioprofile blib/man1/pt-ioprofile.1p \
          bin/pt-kill blib/man1/pt-kill.1p \
          bin/pt-mext blib/man1/pt-mext.1p \
          bin/pt-mysql-summary blib/man1/pt-mysql-summary.1p \
          bin/pt-online-schema-change blib/man1/pt-online-schema-change.1p \
          bin/pt-pmp blib/man1/pt-pmp.1p \
          bin/pt-query-digest blib/man1/pt-query-digest.1p \
          bin/pt-secure-collect blib/man1/pt-secure-collect.1p \
          bin/pt-show-grants blib/man1/pt-show-grants.1p \
          bin/pt-sift blib/man1/pt-sift.1p \
          bin/pt-slave-delay blib/man1/pt-slave-delay.1p \
          bin/pt-slave-find blib/man1/pt-slave-find.1p \
          bin/pt-slave-restart blib/man1/pt-slave-restart.1p \
          bin/pt-stalk blib/man1/pt-stalk.1p \
          bin/pt-summary blib/man1/pt-summary.1p \
          bin/pt-table-checksum blib/man1/pt-table-checksum.1p \
          bin/pt-table-sync blib/man1/pt-table-sync.1p \
          bin/pt-table-usage blib/man1/pt-table-usage.1p \
          bin/pt-upgrade blib/man1/pt-upgrade.1p \
          bin/pt-variable-advisor blib/man1/pt-variable-advisor.1p \
          bin/pt-visual-explain blib/man1/pt-visual-explain.1p \
          docs/percona-toolkit.pod blib/man1/percona-toolkit.1p




# --- MakeMaker processPL section:


# --- MakeMaker installbin section:

EXE_FILES = bin/pt-align bin/pt-archiver bin/pt-config-diff bin/pt-deadlock-logger bin/pt-diskstats bin/pt-duplicate-key-checker bin/pt-fifo-split bin/pt-find bin/pt-fingerprint bin/pt-fk-error-logger bin/pt-heartbeat bin/pt-index-usage bin/pt-ioprofile bin/pt-kill bin/pt-mext bin/pt-mysql-summary bin/pt-online-schema-change bin/pt-pmp bin/pt-query-digest bin/pt-secure-collect bin/pt-show-grants bin/pt-sift bin/pt-slave-delay bin/pt-slave-find bin/pt-slave-restart bin/pt-stalk bin/pt-summary bin/pt-table-checksum bin/pt-table-sync bin/pt-table-usage bin/pt-upgrade bin/pt-variable-advisor bin/pt-visual-explain

pure_all :: $(INST_SCRIPT)/pt-query-digest $(INST_SCRIPT)/pt-table-usage $(INST_SCRIPT)/pt-secure-collect $(INST_SCRIPT)/pt-pmp $(INST_SCRIPT)/pt-kill $(INST_SCRIPT)/pt-fk-error-logger $(INST_SCRIPT)/pt-stalk $(INST_SCRIPT)/pt-find $(INST_SCRIPT)/pt-summary $(INST_SCRIPT)/pt-slave-restart $(INST_SCRIPT)/pt-upgrade $(INST_SCRIPT)/pt-ioprofile $(INST_SCRIPT)/pt-show-grants $(INST_SCRIPT)/pt-table-sync $(INST_SCRIPT)/pt-online-schema-change $(INST_SCRIPT)/pt-mysql-summary $(INST_SCRIPT)/pt-deadlock-logger $(INST_SCRIPT)/pt-sift $(INST_SCRIPT)/pt-align $(INST_SCRIPT)/pt-heartbeat $(INST_SCRIPT)/pt-duplicate-key-checker $(INST_SCRIPT)/pt-config-diff $(INST_SCRIPT)/pt-mext $(INST_SCRIPT)/pt-visual-explain $(INST_SCRIPT)/pt-table-checksum $(INST_SCRIPT)/pt-fifo-split $(INST_SCRIPT)/pt-fingerprint $(INST_SCRIPT)/pt-archiver $(INST_SCRIPT)/pt-index-usage $(INST_SCRIPT)/pt-variable-advisor $(INST_SCRIPT)/pt-slave-find $(INST_SCRIPT)/pt-slave-delay $(INST_SCRIPT)/pt-diskstats
        $(NOECHO) $(NOOP)

realclean ::
        $(RM_F) \
          $(INST_SCRIPT)/pt-query-digest $(INST_SCRIPT)/pt-table-usage \
          $(INST_SCRIPT)/pt-secure-collect $(INST_SCRIPT)/pt-pmp \
          $(INST_SCRIPT)/pt-kill $(INST_SCRIPT)/pt-fk-error-logger \
          $(INST_SCRIPT)/pt-stalk $(INST_SCRIPT)/pt-find \
          $(INST_SCRIPT)/pt-summary $(INST_SCRIPT)/pt-slave-restart \
          $(INST_SCRIPT)/pt-upgrade $(INST_SCRIPT)/pt-ioprofile \
          $(INST_SCRIPT)/pt-show-grants $(INST_SCRIPT)/pt-table-sync \
          $(INST_SCRIPT)/pt-online-schema-change $(INST_SCRIPT)/pt-mysql-summary \
          $(INST_SCRIPT)/pt-deadlock-logger $(INST_SCRIPT)/pt-sift \
          $(INST_SCRIPT)/pt-align $(INST_SCRIPT)/pt-heartbeat \
          $(INST_SCRIPT)/pt-duplicate-key-checker $(INST_SCRIPT)/pt-config-diff \
          $(INST_SCRIPT)/pt-mext $(INST_SCRIPT)/pt-visual-explain \
          $(INST_SCRIPT)/pt-table-checksum $(INST_SCRIPT)/pt-fifo-split \
          $(INST_SCRIPT)/pt-fingerprint $(INST_SCRIPT)/pt-archiver \
          $(INST_SCRIPT)/pt-index-usage $(INST_SCRIPT)/pt-variable-advisor \
          $(INST_SCRIPT)/pt-slave-find $(INST_SCRIPT)/pt-slave-delay \
          $(INST_SCRIPT)/pt-diskstats

$(INST_SCRIPT)/pt-query-digest : bin/pt-query-digest $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-query-digest
        $(CP) bin/pt-query-digest $(INST_SCRIPT)/pt-query-digest
        $(FIXIN) $(INST_SCRIPT)/pt-query-digest
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-query-digest

$(INST_SCRIPT)/pt-table-usage : bin/pt-table-usage $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-table-usage
        $(CP) bin/pt-table-usage $(INST_SCRIPT)/pt-table-usage
        $(FIXIN) $(INST_SCRIPT)/pt-table-usage
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-table-usage

$(INST_SCRIPT)/pt-secure-collect : bin/pt-secure-collect $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-secure-collect
        $(CP) bin/pt-secure-collect $(INST_SCRIPT)/pt-secure-collect
        $(FIXIN) $(INST_SCRIPT)/pt-secure-collect
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-secure-collect

$(INST_SCRIPT)/pt-pmp : bin/pt-pmp $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-pmp
        $(CP) bin/pt-pmp $(INST_SCRIPT)/pt-pmp
        $(FIXIN) $(INST_SCRIPT)/pt-pmp
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-pmp

$(INST_SCRIPT)/pt-kill : bin/pt-kill $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-kill
        $(CP) bin/pt-kill $(INST_SCRIPT)/pt-kill
        $(FIXIN) $(INST_SCRIPT)/pt-kill
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-kill

$(INST_SCRIPT)/pt-fk-error-logger : bin/pt-fk-error-logger $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-fk-error-logger
        $(CP) bin/pt-fk-error-logger $(INST_SCRIPT)/pt-fk-error-logger
        $(FIXIN) $(INST_SCRIPT)/pt-fk-error-logger
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-fk-error-logger

$(INST_SCRIPT)/pt-stalk : bin/pt-stalk $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-stalk
        $(CP) bin/pt-stalk $(INST_SCRIPT)/pt-stalk
        $(FIXIN) $(INST_SCRIPT)/pt-stalk
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-stalk

$(INST_SCRIPT)/pt-find : bin/pt-find $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-find
        $(CP) bin/pt-find $(INST_SCRIPT)/pt-find
        $(FIXIN) $(INST_SCRIPT)/pt-find
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-find

$(INST_SCRIPT)/pt-summary : bin/pt-summary $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-summary
        $(CP) bin/pt-summary $(INST_SCRIPT)/pt-summary
        $(FIXIN) $(INST_SCRIPT)/pt-summary
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-summary

$(INST_SCRIPT)/pt-slave-restart : bin/pt-slave-restart $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-slave-restart
        $(CP) bin/pt-slave-restart $(INST_SCRIPT)/pt-slave-restart
        $(FIXIN) $(INST_SCRIPT)/pt-slave-restart
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-slave-restart

$(INST_SCRIPT)/pt-upgrade : bin/pt-upgrade $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-upgrade
        $(CP) bin/pt-upgrade $(INST_SCRIPT)/pt-upgrade
        $(FIXIN) $(INST_SCRIPT)/pt-upgrade
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-upgrade

$(INST_SCRIPT)/pt-ioprofile : bin/pt-ioprofile $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-ioprofile
        $(CP) bin/pt-ioprofile $(INST_SCRIPT)/pt-ioprofile
        $(FIXIN) $(INST_SCRIPT)/pt-ioprofile
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-ioprofile

$(INST_SCRIPT)/pt-show-grants : bin/pt-show-grants $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-show-grants
        $(CP) bin/pt-show-grants $(INST_SCRIPT)/pt-show-grants
        $(FIXIN) $(INST_SCRIPT)/pt-show-grants
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-show-grants

$(INST_SCRIPT)/pt-table-sync : bin/pt-table-sync $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-table-sync
        $(CP) bin/pt-table-sync $(INST_SCRIPT)/pt-table-sync
        $(FIXIN) $(INST_SCRIPT)/pt-table-sync
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-table-sync

$(INST_SCRIPT)/pt-online-schema-change : bin/pt-online-schema-change $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-online-schema-change
        $(CP) bin/pt-online-schema-change $(INST_SCRIPT)/pt-online-schema-change
        $(FIXIN) $(INST_SCRIPT)/pt-online-schema-change
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-online-schema-change

$(INST_SCRIPT)/pt-mysql-summary : bin/pt-mysql-summary $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-mysql-summary
        $(CP) bin/pt-mysql-summary $(INST_SCRIPT)/pt-mysql-summary
        $(FIXIN) $(INST_SCRIPT)/pt-mysql-summary
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-mysql-summary

$(INST_SCRIPT)/pt-deadlock-logger : bin/pt-deadlock-logger $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-deadlock-logger
        $(CP) bin/pt-deadlock-logger $(INST_SCRIPT)/pt-deadlock-logger
        $(FIXIN) $(INST_SCRIPT)/pt-deadlock-logger
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-deadlock-logger

$(INST_SCRIPT)/pt-sift : bin/pt-sift $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-sift
        $(CP) bin/pt-sift $(INST_SCRIPT)/pt-sift
        $(FIXIN) $(INST_SCRIPT)/pt-sift
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-sift

$(INST_SCRIPT)/pt-align : bin/pt-align $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-align
        $(CP) bin/pt-align $(INST_SCRIPT)/pt-align
        $(FIXIN) $(INST_SCRIPT)/pt-align
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-align

$(INST_SCRIPT)/pt-heartbeat : bin/pt-heartbeat $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-heartbeat
        $(CP) bin/pt-heartbeat $(INST_SCRIPT)/pt-heartbeat
        $(FIXIN) $(INST_SCRIPT)/pt-heartbeat
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-heartbeat

$(INST_SCRIPT)/pt-duplicate-key-checker : bin/pt-duplicate-key-checker $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-duplicate-key-checker
        $(CP) bin/pt-duplicate-key-checker $(INST_SCRIPT)/pt-duplicate-key-checker
        $(FIXIN) $(INST_SCRIPT)/pt-duplicate-key-checker
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-duplicate-key-checker

$(INST_SCRIPT)/pt-config-diff : bin/pt-config-diff $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-config-diff
        $(CP) bin/pt-config-diff $(INST_SCRIPT)/pt-config-diff
        $(FIXIN) $(INST_SCRIPT)/pt-config-diff
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-config-diff

$(INST_SCRIPT)/pt-mext : bin/pt-mext $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-mext
        $(CP) bin/pt-mext $(INST_SCRIPT)/pt-mext
        $(FIXIN) $(INST_SCRIPT)/pt-mext
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-mext

$(INST_SCRIPT)/pt-visual-explain : bin/pt-visual-explain $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-visual-explain
        $(CP) bin/pt-visual-explain $(INST_SCRIPT)/pt-visual-explain
        $(FIXIN) $(INST_SCRIPT)/pt-visual-explain
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-visual-explain

$(INST_SCRIPT)/pt-table-checksum : bin/pt-table-checksum $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-table-checksum
        $(CP) bin/pt-table-checksum $(INST_SCRIPT)/pt-table-checksum
        $(FIXIN) $(INST_SCRIPT)/pt-table-checksum
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-table-checksum

$(INST_SCRIPT)/pt-fifo-split : bin/pt-fifo-split $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-fifo-split
        $(CP) bin/pt-fifo-split $(INST_SCRIPT)/pt-fifo-split
        $(FIXIN) $(INST_SCRIPT)/pt-fifo-split
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-fifo-split

$(INST_SCRIPT)/pt-fingerprint : bin/pt-fingerprint $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-fingerprint
        $(CP) bin/pt-fingerprint $(INST_SCRIPT)/pt-fingerprint
        $(FIXIN) $(INST_SCRIPT)/pt-fingerprint
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-fingerprint

$(INST_SCRIPT)/pt-archiver : bin/pt-archiver $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-archiver
        $(CP) bin/pt-archiver $(INST_SCRIPT)/pt-archiver
        $(FIXIN) $(INST_SCRIPT)/pt-archiver
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-archiver

$(INST_SCRIPT)/pt-index-usage : bin/pt-index-usage $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-index-usage
        $(CP) bin/pt-index-usage $(INST_SCRIPT)/pt-index-usage
        $(FIXIN) $(INST_SCRIPT)/pt-index-usage
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-index-usage

$(INST_SCRIPT)/pt-variable-advisor : bin/pt-variable-advisor $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-variable-advisor
        $(CP) bin/pt-variable-advisor $(INST_SCRIPT)/pt-variable-advisor
        $(FIXIN) $(INST_SCRIPT)/pt-variable-advisor
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-variable-advisor

$(INST_SCRIPT)/pt-slave-find : bin/pt-slave-find $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-slave-find
        $(CP) bin/pt-slave-find $(INST_SCRIPT)/pt-slave-find
        $(FIXIN) $(INST_SCRIPT)/pt-slave-find
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-slave-find

$(INST_SCRIPT)/pt-slave-delay : bin/pt-slave-delay $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-slave-delay
        $(CP) bin/pt-slave-delay $(INST_SCRIPT)/pt-slave-delay
        $(FIXIN) $(INST_SCRIPT)/pt-slave-delay
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-slave-delay

$(INST_SCRIPT)/pt-diskstats : bin/pt-diskstats $(FIRST_MAKEFILE) $(INST_SCRIPT)$(DFSEP).exists $(INST_BIN)$(DFSEP).exists
        $(NOECHO) $(RM_F) $(INST_SCRIPT)/pt-diskstats
        $(CP) bin/pt-diskstats $(INST_SCRIPT)/pt-diskstats
        $(FIXIN) $(INST_SCRIPT)/pt-diskstats
        -$(NOECHO) $(CHMOD) $(PERM_RWX) $(INST_SCRIPT)/pt-diskstats



# --- MakeMaker subdirs section:

# none

# --- MakeMaker clean_subdirs section:
clean_subdirs :
        $(NOECHO) $(NOOP)


# --- MakeMaker clean section:

# Delete temporary files but do not touch installed files. We don't delete
# the Makefile here so a later make realclean still has a makefile to use.

clean :: clean_subdirs
        - $(RM_F) \
          $(BASEEXT).bso $(BASEEXT).def \
          $(BASEEXT).exp $(BASEEXT).x \
          $(BOOTSTRAP) $(INST_ARCHAUTODIR)/extralibs.all \
          $(INST_ARCHAUTODIR)/extralibs.ld $(MAKE_APERL_FILE) \
          *$(LIB_EXT) *$(OBJ_EXT) \
          *perl.core MYMETA.json \
          MYMETA.yml blibdirs.ts \
          core core.*perl.*.? \
          core.[0-9] core.[0-9][0-9] \
          core.[0-9][0-9][0-9] core.[0-9][0-9][0-9][0-9] \
          core.[0-9][0-9][0-9][0-9][0-9] lib$(BASEEXT).def \
          mon.out perl \
          perl$(EXE_EXT) perl.exe \
          perlmain.c pm_to_blib \
          pm_to_blib.ts so_locations \
          tmon.out
        - $(RM_RF) \
          blib
          $(NOECHO) $(RM_F) $(MAKEFILE_OLD)
        - $(MV) $(FIRST_MAKEFILE) $(MAKEFILE_OLD) $(DEV_NULL)


# --- MakeMaker realclean_subdirs section:
realclean_subdirs :
        $(NOECHO) $(NOOP)


# --- MakeMaker realclean section:
# Delete temporary files (via clean) and also delete dist files
realclean purge ::  clean realclean_subdirs
        - $(RM_F) \
          $(FIRST_MAKEFILE) $(MAKEFILE_OLD)
        - $(RM_RF) \
          $(DISTVNAME)


# --- MakeMaker metafile section:
metafile : create_distdir
        $(NOECHO) $(ECHO) Generating META.yml
        $(NOECHO) $(ECHO) '---' > META_new.yml
        $(NOECHO) $(ECHO) 'abstract: unknown' >> META_new.yml
        $(NOECHO) $(ECHO) 'author:' >> META_new.yml
        $(NOECHO) $(ECHO) '  - unknown' >> META_new.yml
        $(NOECHO) $(ECHO) 'build_requires:' >> META_new.yml
        $(NOECHO) $(ECHO) '  ExtUtils::MakeMaker: '\''0'\''' >> META_new.yml
        $(NOECHO) $(ECHO) 'configure_requires:' >> META_new.yml
        $(NOECHO) $(ECHO) '  ExtUtils::MakeMaker: '\''0'\''' >> META_new.yml
        $(NOECHO) $(ECHO) 'dynamic_config: 1' >> META_new.yml
        $(NOECHO) $(ECHO) 'generated_by: '\''ExtUtils::MakeMaker version 7.0401, CPAN::Meta::Converter version 2.150001'\''' >> META_new.yml
        $(NOECHO) $(ECHO) 'license: unknown' >> META_new.yml
        $(NOECHO) $(ECHO) 'meta-spec:' >> META_new.yml
        $(NOECHO) $(ECHO) '  url: http://module-build.sourceforge.net/META-spec-v1.4.html' >> META_new.yml
        $(NOECHO) $(ECHO) '  version: '\''1.4'\''' >> META_new.yml
        $(NOECHO) $(ECHO) 'name: percona-toolkit' >> META_new.yml
        $(NOECHO) $(ECHO) 'no_index:' >> META_new.yml
        $(NOECHO) $(ECHO) '  directory:' >> META_new.yml
        $(NOECHO) $(ECHO) '    - t' >> META_new.yml
        $(NOECHO) $(ECHO) '    - inc' >> META_new.yml
        $(NOECHO) $(ECHO) 'requires:' >> META_new.yml
        $(NOECHO) $(ECHO) '  DBD::mysql: '\''3'\''' >> META_new.yml
        $(NOECHO) $(ECHO) '  DBI: '\''1.46'\''' >> META_new.yml
        $(NOECHO) $(ECHO) 'version: v3.0.11' >> META_new.yml
        -$(NOECHO) $(MV) META_new.yml $(DISTVNAME)/META.yml
        $(NOECHO) $(ECHO) Generating META.json
        $(NOECHO) $(ECHO) '{' > META_new.json
        $(NOECHO) $(ECHO) '   "abstract" : "unknown",' >> META_new.json
        $(NOECHO) $(ECHO) '   "author" : [' >> META_new.json
        $(NOECHO) $(ECHO) '      "unknown"' >> META_new.json
        $(NOECHO) $(ECHO) '   ],' >> META_new.json
        $(NOECHO) $(ECHO) '   "dynamic_config" : 1,' >> META_new.json
        $(NOECHO) $(ECHO) '   "generated_by" : "ExtUtils::MakeMaker version 7.0401, CPAN::Meta::Converter version 2.150001",' >> META_new.json
        $(NOECHO) $(ECHO) '   "license" : [' >> META_new.json
        $(NOECHO) $(ECHO) '      "unknown"' >> META_new.json
        $(NOECHO) $(ECHO) '   ],' >> META_new.json
        $(NOECHO) $(ECHO) '   "meta-spec" : {' >> META_new.json
        $(NOECHO) $(ECHO) '      "url" : "http://search.cpan.org/perldoc?CPAN::Meta::Spec",' >> META_new.json
        $(NOECHO) $(ECHO) '      "version" : "2"' >> META_new.json
        $(NOECHO) $(ECHO) '   },' >> META_new.json
        $(NOECHO) $(ECHO) '   "name" : "percona-toolkit",' >> META_new.json
        $(NOECHO) $(ECHO) '   "no_index" : {' >> META_new.json
        $(NOECHO) $(ECHO) '      "directory" : [' >> META_new.json
        $(NOECHO) $(ECHO) '         "t",' >> META_new.json
        $(NOECHO) $(ECHO) '         "inc"' >> META_new.json
        $(NOECHO) $(ECHO) '      ]' >> META_new.json
        $(NOECHO) $(ECHO) '   },' >> META_new.json
        $(NOECHO) $(ECHO) '   "prereqs" : {' >> META_new.json
        $(NOECHO) $(ECHO) '      "build" : {' >> META_new.json
        $(NOECHO) $(ECHO) '         "requires" : {' >> META_new.json
        $(NOECHO) $(ECHO) '            "ExtUtils::MakeMaker" : "0"' >> META_new.json
        $(NOECHO) $(ECHO) '         }' >> META_new.json
        $(NOECHO) $(ECHO) '      },' >> META_new.json
        $(NOECHO) $(ECHO) '      "configure" : {' >> META_new.json
        $(NOECHO) $(ECHO) '         "requires" : {' >> META_new.json
        $(NOECHO) $(ECHO) '            "ExtUtils::MakeMaker" : "0"' >> META_new.json
        $(NOECHO) $(ECHO) '         }' >> META_new.json
        $(NOECHO) $(ECHO) '      },' >> META_new.json
        $(NOECHO) $(ECHO) '      "runtime" : {' >> META_new.json
        $(NOECHO) $(ECHO) '         "requires" : {' >> META_new.json
        $(NOECHO) $(ECHO) '            "DBD::mysql" : "3",' >> META_new.json
        $(NOECHO) $(ECHO) '            "DBI" : "1.46"' >> META_new.json
        $(NOECHO) $(ECHO) '         }' >> META_new.json
        $(NOECHO) $(ECHO) '      }' >> META_new.json
        $(NOECHO) $(ECHO) '   },' >> META_new.json
        $(NOECHO) $(ECHO) '   "release_status" : "stable",' >> META_new.json
        $(NOECHO) $(ECHO) '   "version" : "v3.0.11"' >> META_new.json
        $(NOECHO) $(ECHO) '}' >> META_new.json
        -$(NOECHO) $(MV) META_new.json $(DISTVNAME)/META.json


# --- MakeMaker signature section:
signature :
        cpansign -s


# --- MakeMaker dist_basics section:
distclean :: realclean distcheck
        $(NOECHO) $(NOOP)

distcheck :
        $(PERLRUN) "-MExtUtils::Manifest=fullcheck" -e fullcheck

skipcheck :
        $(PERLRUN) "-MExtUtils::Manifest=skipcheck" -e skipcheck

manifest :
        $(PERLRUN) "-MExtUtils::Manifest=mkmanifest" -e mkmanifest

veryclean : realclean
        $(RM_F) *~ */*~ *.orig */*.orig *.bak */*.bak *.old */*.old



# --- MakeMaker dist_core section:

dist : $(DIST_DEFAULT) $(FIRST_MAKEFILE)
        $(NOECHO) $(ABSPERLRUN) -l -e 'print '\''Warning: Makefile possibly out of date with $(VERSION_FROM)'\''' \
          -e '    if -e '\''$(VERSION_FROM)'\'' and -M '\''$(VERSION_FROM)'\'' < -M '\''$(FIRST_MAKEFILE)'\'';' --

tardist : $(DISTVNAME).tar$(SUFFIX)
        $(NOECHO) $(NOOP)

uutardist : $(DISTVNAME).tar$(SUFFIX)
        uuencode $(DISTVNAME).tar$(SUFFIX) $(DISTVNAME).tar$(SUFFIX) > $(DISTVNAME).tar$(SUFFIX)_uu
        $(NOECHO) $(ECHO) 'Created $(DISTVNAME).tar$(SUFFIX)_uu'

$(DISTVNAME).tar$(SUFFIX) : distdir
        $(PREOP)
        $(TO_UNIX)
        $(TAR) $(TARFLAGS) $(DISTVNAME).tar $(DISTVNAME)
        $(RM_RF) $(DISTVNAME)
        $(COMPRESS) $(DISTVNAME).tar
        $(NOECHO) $(ECHO) 'Created $(DISTVNAME).tar$(SUFFIX)'
        $(POSTOP)

zipdist : $(DISTVNAME).zip
        $(NOECHO) $(NOOP)

$(DISTVNAME).zip : distdir
        $(PREOP)
        $(ZIP) $(ZIPFLAGS) $(DISTVNAME).zip $(DISTVNAME)
        $(RM_RF) $(DISTVNAME)
        $(NOECHO) $(ECHO) 'Created $(DISTVNAME).zip'
        $(POSTOP)

shdist : distdir
        $(PREOP)
        $(SHAR) $(DISTVNAME) > $(DISTVNAME).shar
        $(RM_RF) $(DISTVNAME)
        $(NOECHO) $(ECHO) 'Created $(DISTVNAME).shar'
        $(POSTOP)


# --- MakeMaker distdir section:
create_distdir :
        $(RM_RF) $(DISTVNAME)
        $(PERLRUN) "-MExtUtils::Manifest=manicopy,maniread" \
                -e "manicopy(maniread(),'$(DISTVNAME)', '$(DIST_CP)');"

distdir : create_distdir distmeta
        $(NOECHO) $(NOOP)



# --- MakeMaker dist_test section:
disttest : distdir
        cd $(DISTVNAME) && $(ABSPERLRUN) Makefile.PL
        cd $(DISTVNAME) && $(MAKE) $(PASTHRU)
        cd $(DISTVNAME) && $(MAKE) test $(PASTHRU)



# --- MakeMaker dist_ci section:

ci :
        $(PERLRUN) "-MExtUtils::Manifest=maniread" \
          -e "@all = keys %{ maniread() };" \
          -e "print(qq{Executing $(CI) @all\n}); system(qq{$(CI) @all});" \
          -e "print(qq{Executing $(RCS_LABEL) ...\n}); system(qq{$(RCS_LABEL) @all});"


# --- MakeMaker distmeta section:
distmeta : create_distdir metafile
        $(NOECHO) cd $(DISTVNAME) && $(ABSPERLRUN) -MExtUtils::Manifest=maniadd -e 'exit unless -e q{META.yml};' \
          -e 'eval { maniadd({q{META.yml} => q{Module YAML meta-data (added by MakeMaker)}}) }' \
          -e '    or print "Could not add META.yml to MANIFEST: $$$${'\''@'\''}\n"' --
        $(NOECHO) cd $(DISTVNAME) && $(ABSPERLRUN) -MExtUtils::Manifest=maniadd -e 'exit unless -f q{META.json};' \
          -e 'eval { maniadd({q{META.json} => q{Module JSON meta-data (added by MakeMaker)}}) }' \
          -e '    or print "Could not add META.json to MANIFEST: $$$${'\''@'\''}\n"' --



# --- MakeMaker distsignature section:
distsignature : create_distdir
        $(NOECHO) cd $(DISTVNAME) && $(ABSPERLRUN) -MExtUtils::Manifest=maniadd -e 'eval { maniadd({q{SIGNATURE} => q{Public-key signature (added by MakeMaker)}}) }' \
          -e '    or print "Could not add SIGNATURE to MANIFEST: $$$${'\''@'\''}\n"' --
        $(NOECHO) cd $(DISTVNAME) && $(TOUCH) SIGNATURE
        cd $(DISTVNAME) && cpansign -s



# --- MakeMaker install section:

install :: pure_install doc_install
        $(NOECHO) $(NOOP)

install_perl :: pure_perl_install doc_perl_install
        $(NOECHO) $(NOOP)

install_site :: pure_site_install doc_site_install
        $(NOECHO) $(NOOP)

install_vendor :: pure_vendor_install doc_vendor_install
        $(NOECHO) $(NOOP)

pure_install :: pure_$(INSTALLDIRS)_install
        $(NOECHO) $(NOOP)

doc_install :: doc_$(INSTALLDIRS)_install
        $(NOECHO) $(NOOP)

pure__install : pure_site_install
        $(NOECHO) $(ECHO) INSTALLDIRS not defined, defaulting to INSTALLDIRS=site

doc__install : doc_site_install
        $(NOECHO) $(ECHO) INSTALLDIRS not defined, defaulting to INSTALLDIRS=site

pure_perl_install :: all
        $(NOECHO) umask 022; $(MOD_INSTALL) \
                "$(INST_LIB)" "$(DESTINSTALLPRIVLIB)" \
                "$(INST_ARCHLIB)" "$(DESTINSTALLARCHLIB)" \
                "$(INST_BIN)" "$(DESTINSTALLBIN)" \
                "$(INST_SCRIPT)" "$(DESTINSTALLSCRIPT)" \
                "$(INST_MAN1DIR)" "$(DESTINSTALLMAN1DIR)" \
                "$(INST_MAN3DIR)" "$(DESTINSTALLMAN3DIR)"
        $(NOECHO) $(WARN_IF_OLD_PACKLIST) \
                "$(SITEARCHEXP)/auto/$(FULLEXT)"


pure_site_install :: all
        $(NOECHO) umask 02; $(MOD_INSTALL) \
                read "$(SITEARCHEXP)/auto/$(FULLEXT)/.packlist" \
                write "$(DESTINSTALLSITEARCH)/auto/$(FULLEXT)/.packlist" \
                "$(INST_LIB)" "$(DESTINSTALLSITELIB)" \
                "$(INST_ARCHLIB)" "$(DESTINSTALLSITEARCH)" \
                "$(INST_BIN)" "$(DESTINSTALLSITEBIN)" \
                "$(INST_SCRIPT)" "$(DESTINSTALLSITESCRIPT)" \
                "$(INST_MAN1DIR)" "$(DESTINSTALLSITEMAN1DIR)" \
                "$(INST_MAN3DIR)" "$(DESTINSTALLSITEMAN3DIR)"
        $(NOECHO) $(WARN_IF_OLD_PACKLIST) \
                "$(PERL_ARCHLIB)/auto/$(FULLEXT)"

pure_vendor_install :: all
        $(NOECHO) umask 022; $(MOD_INSTALL) \
                "$(INST_LIB)" "$(DESTINSTALLVENDORLIB)" \
                "$(INST_ARCHLIB)" "$(DESTINSTALLVENDORARCH)" \
                "$(INST_BIN)" "$(DESTINSTALLVENDORBIN)" \
                "$(INST_SCRIPT)" "$(DESTINSTALLVENDORSCRIPT)" \
                "$(INST_MAN1DIR)" "$(DESTINSTALLVENDORMAN1DIR)" \
                "$(INST_MAN3DIR)" "$(DESTINSTALLVENDORMAN3DIR)"


doc_perl_install :: all

doc_site_install :: all
        $(NOECHO) $(ECHO) Appending installation info to "$(DESTINSTALLSITEARCH)/perllocal.pod"
        -$(NOECHO) umask 02; $(MKPATH) "$(DESTINSTALLSITEARCH)"
        -$(NOECHO) umask 02; $(DOC_INSTALL) \
                "Module" "$(NAME)" \
                "installed into" $(INSTALLSITELIB) \
                LINKTYPE "$(LINKTYPE)" \
                VERSION "$(VERSION)" \
                EXE_FILES "$(EXE_FILES)" \
                >> "$(DESTINSTALLSITEARCH)/perllocal.pod"

doc_vendor_install :: all


uninstall :: uninstall_from_$(INSTALLDIRS)dirs
        $(NOECHO) $(NOOP)

uninstall_from_perldirs ::

uninstall_from_sitedirs ::
        $(NOECHO) $(UNINSTALL) "$(SITEARCHEXP)/auto/$(FULLEXT)/.packlist"

uninstall_from_vendordirs ::


# --- MakeMaker force section:
# Phony target to force checking subdirectories.
FORCE :
        $(NOECHO) $(NOOP)


# --- MakeMaker perldepend section:


# --- MakeMaker makefile section:
# We take a very conservative approach here, but it's worth it.
# We move Makefile to Makefile.old here to avoid gnu make looping.
$(FIRST_MAKEFILE) : Makefile.PL $(CONFIGDEP)
        $(NOECHO) $(ECHO) "Makefile out-of-date with respect to $?"
        $(NOECHO) $(ECHO) "Cleaning current config before rebuilding Makefile..."
        -$(NOECHO) $(RM_F) $(MAKEFILE_OLD)
        -$(NOECHO) $(MV)   $(FIRST_MAKEFILE) $(MAKEFILE_OLD)
        - $(MAKE) $(USEMAKEFILE) $(MAKEFILE_OLD) clean $(DEV_NULL)
        $(PERLRUN) Makefile.PL
        $(NOECHO) $(ECHO) "==> Your Makefile has been rebuilt. <=="
        $(NOECHO) $(ECHO) "==> Please rerun the $(MAKE) command.  <=="
        $(FALSE)



# --- MakeMaker staticmake section:

# --- MakeMaker makeaperl section ---
MAP_TARGET    = perl
FULLPERL      = "/usr/bin/perl"

$(MAP_TARGET) :: static $(MAKE_APERL_FILE)
        $(MAKE) $(USEMAKEFILE) $(MAKE_APERL_FILE) $@

$(MAKE_APERL_FILE) : $(FIRST_MAKEFILE) pm_to_blib
        $(NOECHO) $(ECHO) Writing \"$(MAKE_APERL_FILE)\" for this $(MAP_TARGET)
        $(NOECHO) $(PERLRUNINST) \
                Makefile.PL DIR="" \
                MAKEFILE=$(MAKE_APERL_FILE) LINKTYPE=static \
                MAKEAPERL=1 NORECURS=1 CCCDLFLAGS=


# --- MakeMaker test section:

TEST_VERBOSE=0
TEST_TYPE=test_$(LINKTYPE)
TEST_FILE = test.pl
TEST_FILES = t/*.t
TESTDB_SW = -d

testdb :: testdb_$(LINKTYPE)

test :: $(TEST_TYPE) subdirs-test

subdirs-test ::
        $(NOECHO) $(NOOP)


test_dynamic :: pure_all
        PERL_DL_NONLAZY=1 $(FULLPERLRUN) "-MExtUtils::Command::MM" "-MTest::Harness" "-e" "undef *Test::Harness::Switches; test_harness($(TEST_VERBOSE), '$(INST_LIB)', '$(INST_ARCHLIB)')" $(TEST_FILES)

testdb_dynamic :: pure_all
        PERL_DL_NONLAZY=1 $(FULLPERLRUN) $(TESTDB_SW) "-I$(INST_LIB)" "-I$(INST_ARCHLIB)" $(TEST_FILE)

test_ : test_dynamic

test_static :: test_dynamic
testdb_static :: testdb_dynamic


# --- MakeMaker ppd section:
# Creates a PPD (Perl Package Description) for a binary distribution.
ppd :
        $(NOECHO) $(ECHO) '<SOFTPKG NAME="$(DISTNAME)" VERSION="$(VERSION)">' > $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '    <ABSTRACT></ABSTRACT>' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '    <AUTHOR></AUTHOR>' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '    <IMPLEMENTATION>' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '        <REQUIRE NAME="DBD::mysql" VERSION="3" />' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '        <REQUIRE NAME="DBI::" VERSION="1.46" />' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '        <ARCHITECTURE NAME="s390x-linux-gnu-thread-multi-5.22" />' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '        <CODEBASE HREF="" />' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '    </IMPLEMENTATION>' >> $(DISTNAME).ppd
        $(NOECHO) $(ECHO) '</SOFTPKG>' >> $(DISTNAME).ppd


# --- MakeMaker pm_to_blib section:

pm_to_blib : $(FIRST_MAKEFILE) $(TO_INST_PM)
        $(NOECHO) $(ABSPERLRUN) -MExtUtils::Install -e 'pm_to_blib({@ARGV}, '\''$(INST_LIB)/auto'\'', q[$(PM_FILTER)], '\''$(PERM_DIR)'\'')' -- \
          lib/Advisor.pm blib/lib/Advisor.pm \
          lib/AdvisorRules.pm blib/lib/AdvisorRules.pm \
          lib/BinaryLogParser.pm blib/lib/BinaryLogParser.pm \
          lib/ChangeHandler.pm blib/lib/ChangeHandler.pm \
          lib/CleanupTask.pm blib/lib/CleanupTask.pm \
          lib/CompareQueryTimes.pm blib/lib/CompareQueryTimes.pm \
          lib/CompareResults.pm blib/lib/CompareResults.pm \
          lib/CompareWarnings.pm blib/lib/CompareWarnings.pm \
          lib/CopyRowsInsertSelect.pm blib/lib/CopyRowsInsertSelect.pm \
          lib/Cxn.pm blib/lib/Cxn.pm \
          lib/DSNParser.pm blib/lib/DSNParser.pm \
          lib/Daemon.pm blib/lib/Daemon.pm \
          lib/Diskstats.pm blib/lib/Diskstats.pm \
          lib/DiskstatsGroupByAll.pm blib/lib/DiskstatsGroupByAll.pm \
          lib/DiskstatsGroupByDisk.pm blib/lib/DiskstatsGroupByDisk.pm \
          lib/DiskstatsGroupBySample.pm blib/lib/DiskstatsGroupBySample.pm \
          lib/DiskstatsMenu.pm blib/lib/DiskstatsMenu.pm \
          lib/DuplicateKeyFinder.pm blib/lib/DuplicateKeyFinder.pm \
          lib/EventAggregator.pm blib/lib/EventAggregator.pm \
          lib/EventExecutor.pm blib/lib/EventExecutor.pm \
          lib/EventTimeline.pm blib/lib/EventTimeline.pm \
          lib/ExecutionThrottler.pm blib/lib/ExecutionThrottler.pm \
          lib/ExplainAnalyzer.pm blib/lib/ExplainAnalyzer.pm \
          lib/FakeSth.pm blib/lib/FakeSth.pm \
          lib/FileIterator.pm blib/lib/FileIterator.pm \
          lib/FlowControlWaiter.pm blib/lib/FlowControlWaiter.pm \
          lib/GeneralLogParser.pm blib/lib/GeneralLogParser.pm \
          lib/HTTP/Micro.pm blib/lib/HTTP/Micro.pm \
          lib/IndexLength.pm blib/lib/IndexLength.pm \
          lib/IndexUsage.pm blib/lib/IndexUsage.pm \
          lib/JSONReportFormatter.pm blib/lib/JSONReportFormatter.pm \
          lib/KeySize.pm blib/lib/KeySize.pm \
          lib/Lmo.pm blib/lib/Lmo.pm \
          lib/Lmo/Meta.pm blib/lib/Lmo/Meta.pm \
          lib/Lmo/Object.pm blib/lib/Lmo/Object.pm \
          lib/Lmo/Role.pm blib/lib/Lmo/Role.pm \
          lib/Lmo/Types.pm blib/lib/Lmo/Types.pm \
          lib/Lmo/Utils.pm blib/lib/Lmo/Utils.pm \
          lib/MasterSlave.pm blib/lib/MasterSlave.pm \
          lib/MockSth.pm blib/lib/MockSth.pm \
          lib/MockSync.pm blib/lib/MockSync.pm \
          lib/MockSyncStream.pm blib/lib/MockSyncStream.pm \
          lib/MySQLConfig.pm blib/lib/MySQLConfig.pm \
          lib/MySQLConfigComparer.pm blib/lib/MySQLConfigComparer.pm \
          lib/MySQLProtocolParser.pm blib/lib/MySQLProtocolParser.pm \
          lib/MySQLStatusWaiter.pm blib/lib/MySQLStatusWaiter.pm \
          lib/NibbleIterator.pm blib/lib/NibbleIterator.pm \
          lib/OobNibbleIterator.pm blib/lib/OobNibbleIterator.pm \
          lib/OptionParser.pm blib/lib/OptionParser.pm \
          lib/Outfile.pm blib/lib/Outfile.pm \
          lib/Percona/Test.pm blib/lib/Percona/Test.pm \
          lib/Percona/Toolkit.pm blib/lib/Percona/Toolkit.pm \
          lib/Percona/XtraDB/Cluster.pm blib/lib/Percona/XtraDB/Cluster.pm \
          lib/PerconaTest.pm blib/lib/PerconaTest.pm
        $(NOECHO) $(ABSPERLRUN) -MExtUtils::Install -e 'pm_to_blib({@ARGV}, '\''$(INST_LIB)/auto'\'', q[$(PM_FILTER)], '\''$(PERM_DIR)'\'')' -- \
          lib/Pipeline.pm blib/lib/Pipeline.pm \
          lib/PodParser.pm blib/lib/PodParser.pm \
          lib/Processlist.pm blib/lib/Processlist.pm \
          lib/Progress.pm blib/lib/Progress.pm \
          lib/ProtocolParser.pm blib/lib/ProtocolParser.pm \
          lib/QueryHistory.pm blib/lib/QueryHistory.pm \
          lib/QueryIterator.pm blib/lib/QueryIterator.pm \
          lib/QueryParser.pm blib/lib/QueryParser.pm \
          lib/QueryReportFormatter.pm blib/lib/QueryReportFormatter.pm \
          lib/QueryReview.pm blib/lib/QueryReview.pm \
          lib/QueryRewriter.pm blib/lib/QueryRewriter.pm \
          lib/Quoter.pm blib/lib/Quoter.pm \
          lib/RawLogParser.pm blib/lib/RawLogParser.pm \
          lib/ReadKeyMini.pm blib/lib/ReadKeyMini.pm \
          lib/ReplicaLagWaiter.pm blib/lib/ReplicaLagWaiter.pm \
          lib/ReportFormatter.pm blib/lib/ReportFormatter.pm \
          lib/ResultIterator.pm blib/lib/ResultIterator.pm \
          lib/ResultWriter.pm blib/lib/ResultWriter.pm \
          lib/Retry.pm blib/lib/Retry.pm \
          lib/RowChecksum.pm blib/lib/RowChecksum.pm \
          lib/RowDiff.pm blib/lib/RowDiff.pm \
          lib/Runtime.pm blib/lib/Runtime.pm \
          lib/SQLParser.pm blib/lib/SQLParser.pm \
          lib/Safeguards.pm blib/lib/Safeguards.pm \
          lib/Sandbox.pm blib/lib/Sandbox.pm \
          lib/Schema.pm blib/lib/Schema.pm \
          lib/SchemaIterator.pm blib/lib/SchemaIterator.pm \
          lib/SimpleTCPDumpParser.pm blib/lib/SimpleTCPDumpParser.pm \
          lib/SlowLogParser.pm blib/lib/SlowLogParser.pm \
          lib/SlowLogWriter.pm blib/lib/SlowLogWriter.pm \
          lib/SqlModes.pm blib/lib/SqlModes.pm \
          lib/TCPRequestAggregator.pm blib/lib/TCPRequestAggregator.pm \
          lib/TableChecksum.pm blib/lib/TableChecksum.pm \
          lib/TableChunker.pm blib/lib/TableChunker.pm \
          lib/TableNibbler.pm blib/lib/TableNibbler.pm \
          lib/TableParser.pm blib/lib/TableParser.pm \
          lib/TableSyncChunk.pm blib/lib/TableSyncChunk.pm \
          lib/TableSyncGroupBy.pm blib/lib/TableSyncGroupBy.pm \
          lib/TableSyncNibble.pm blib/lib/TableSyncNibble.pm \
          lib/TableSyncStream.pm blib/lib/TableSyncStream.pm \
          lib/TableSyncer.pm blib/lib/TableSyncer.pm \
          lib/TableUsage.pm blib/lib/TableUsage.pm \
          lib/TcpdumpParser.pm blib/lib/TcpdumpParser.pm \
          lib/TextResultSetParser.pm blib/lib/TextResultSetParser.pm \
          lib/Transformers.pm blib/lib/Transformers.pm \
          lib/UpgradeResults.pm blib/lib/UpgradeResults.pm \
          lib/VariableAdvisorRules.pm blib/lib/VariableAdvisorRules.pm \
          lib/VersionCheck.pm blib/lib/VersionCheck.pm \
          lib/VersionCompare.pm blib/lib/VersionCompare.pm \
          lib/VersionParser.pm blib/lib/VersionParser.pm \
          lib/WeightedAvgRate.pm blib/lib/WeightedAvgRate.pm \
          lib/bash/alt_cmds.sh blib/lib/bash/alt_cmds.sh \
          lib/bash/collect.sh blib/lib/bash/collect.sh \
          lib/bash/collect_mysql_info.sh blib/lib/bash/collect_mysql_info.sh
        $(NOECHO) $(ABSPERLRUN) -MExtUtils::Install -e 'pm_to_blib({@ARGV}, '\''$(INST_LIB)/auto'\'', q[$(PM_FILTER)], '\''$(PERM_DIR)'\'')' -- \
          lib/bash/collect_system_info.sh blib/lib/bash/collect_system_info.sh \
          lib/bash/daemon.sh blib/lib/bash/daemon.sh \
          lib/bash/log_warn_die.sh blib/lib/bash/log_warn_die.sh \
          lib/bash/mysql_options.sh blib/lib/bash/mysql_options.sh \
          lib/bash/parse_options.sh blib/lib/bash/parse_options.sh \
          lib/bash/report_formatting.sh blib/lib/bash/report_formatting.sh \
          lib/bash/report_mysql_info.sh blib/lib/bash/report_mysql_info.sh \
          lib/bash/report_system_info.sh blib/lib/bash/report_system_info.sh \
          lib/bash/safeguards.sh blib/lib/bash/safeguards.sh \
          lib/bash/subshell.sh blib/lib/bash/subshell.sh \
          lib/bash/summary_common.sh blib/lib/bash/summary_common.sh \
          lib/bash/tmpdir.sh blib/lib/bash/tmpdir.sh
        $(NOECHO) $(TOUCH) pm_to_blib


# --- MakeMaker selfdocument section:


# --- MakeMaker postamble section:


# End.
