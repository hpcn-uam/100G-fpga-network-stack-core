XVLOG ?= xvlog
XELAB ?= xelab
XSIM ?= xsim

BUILD_DIR := build
TESTBENCH := size_checker_backpressure_tb
SNAPSHOT  := $(TESTBENCH)_snapshot
TB_SRC    := $(CURDIR)/$(TESTBENCH).sv
RTL_SRC   := $(CURDIR)/../RTL/size_checker.v

# Simulations run inside $(BUILD_DIR) so the VCD dump stays out of the source tree.
# Pass/fail is taken from the PASS line, since the xsim exit code on $fatal is not reliable.

.PHONY: all xsim xsim_gui xsim_elab clean
all: xsim

xsim_elab:
	mkdir -p $(BUILD_DIR)
	cd $(BUILD_DIR) && $(XVLOG) $(RTL_SRC)
	cd $(BUILD_DIR) && $(XVLOG) --sv $(TB_SRC)
	cd $(BUILD_DIR) && $(XELAB) -debug typical -s $(SNAPSHOT) $(TESTBENCH)

xsim: xsim_elab
	cd $(BUILD_DIR) && $(XSIM) $(SNAPSHOT) -R | tee xsim_run.log
	grep -q '^PASS' $(BUILD_DIR)/xsim_run.log

xsim_gui: xsim_elab
	cd $(BUILD_DIR) && $(XSIM) $(SNAPSHOT) -gui

clean:
	rm -rf $(BUILD_DIR)
