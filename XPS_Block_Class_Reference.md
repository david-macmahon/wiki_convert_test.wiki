The XPS Block class is used for object instances representing "yellow
block" interfaces in a Simulink design.

An XPS Block object (sometimes referred to as an "xps_object") is
created for each for each "yellow block" in the Simulink design. The
object's fields are used to store instance-specific parameters, while
its methods are called by the toolflow in the generation of the EDK
project.

## Class Properties (Fields) Summary

  - Preset by *xps_object* class
        constructor
      - **[simulink_name](XPS_Block_Class_Fields#simulink_name "wikilink")**:
        the full hierarchical name of the block in Simulink
      - **[parent](XPS_Block_Class_Fields#parent "wikilink")**: the full
        hierarchical name of the block’s parent in Simulink
      - **[xsg_obj](XPS_Block_Class_Fields#xsg_obj "wikilink")**: the
        **xps_block** object of the XSG Core Config block in the design
      - **[type](XPS_Block_Class_Fields#type "wikilink")**: the yellow
        block’s tag label, converted to xps interface type format
  - Customizable for each new child class
      - **[ip_name](XPS_Block_Class_Fields#ip_name "wikilink")**: a
        string that specifies the EDK pcore to instantiate
      - **[ip_version](XPS_Block_Class_Fields#ip_version "wikilink")**:
        a string that specifies the version of the EDK pcore to
        instantiate
      - **[supp_ip_names](XPS_Block_Class_Fields#supp_ip_names "wikilink")**:
        a cell array that specifies supplemental EDK pcores to
        instantiate
      - **[supp_ip_versions](XPS_Block_Class_Fields#supp_ip_versions "wikilink")**:
        a cell array that specifies the versions of supplemental EDK
        pcores
      - **[opb_address_offset](XPS_Block_Class_Fields#opb_address_offset "wikilink")**:
        a decimal number that sets the address space in bytes to
        allocate on the OPB
        bus
      - **[plb_address_offset](XPS_Block_Class_Fields#plb_address_offset "wikilink")**:
        a decimal number that sets the address space in bytes to
        allocate on the PLB
        bus
      - **[opb_address_align](XPS_Block_Class_Fields#opb_address_align "wikilink")**:
        a decimal number that specifies the OPB bus address
        alignment
      - **[plb_address_align](XPS_Block_Class_Fields#plb_address_align "wikilink")**:
        a decimal number that specifies the PLB bus address alignment
      - **[ports](XPS_Block_Class_Fields#ports "wikilink")**: a
        structure that defines the ports on the XSG design IP core
      - **[ext_ports](XPS_Block_Class_Fields#ext_ports "wikilink")**: a
        structure of cell arrays that defines the IP’s external ports in
        the EDK project
      - **[misc_ports](XPS_Block_Class_Fields#misc_ports "wikilink")**:
        a structure of cell arrays that defines ports on the IP core
        that don’t pass through the Simulink design
      - **[buses](XPS_Block_Class_Fields#buses "wikilink")**: a
        structure of structures of cell arrays that specifies bus
        connections to the XSG design IP core
      - **[interfaces](XPS_Block_Class_Fields#interfaces "wikilink")**:
        a structure that specifies bus connections to the IP core
      - **[parameters](XPS_Block_Class_Fields#parameters "wikilink")**:
        a structure that specifies parameters passed to the pcore
        instantiation
      - **[soft_driver](XPS_Block_Class_Fields#soft_driver "wikilink")**:
        a string name of an EDK software driver to include
      - **[c_params](XPS_Block_Class_Fields#c_params "wikilink")**: a
        string that specifies parameters passed to software
      - **[borph_info](XPS_Block_Class_Fields#borph_info "wikilink")**:
        a structure that specifies details for the BORPH interface

## Class Methods Summary

  - **[display](XPS_Block_Class_Methods#display "wikilink")**: displays
    object parameters; for debugging purposes
  - **[drc](XPS_Block_Class_Methods#drc "wikilink")**: runs design rule
    checks
  - **[gen_borf_info](XPS_Block_Class_Methods#gen_borf_info "wikilink")**:
    generates entries in BORPH
    table
  - **[gen_c_core_info](XPS_Block_Class_Methods#gen_c_core_info "wikilink")**:
    makes C address mapping info available externally
  - **[gen_cmds](XPS_Block_Class_Methods#gen_cmds "wikilink")**: adds C
    commands needed for interfacing to block from the TinySH command
    line
  - **[gen_mhs_ip](XPS_Block_Class_Methods#gen_mhs_ip "wikilink")**:
    writes the MHS instantiation of the interface block
  - **[gen_mhs_xsg](XPS_Block_Class_Methods#gen_mhs_xsg "wikilink")**:
    generates the MHS instantiation for the XSG design IP core
  - **[gen_mpd](XPS_Block_Class_Methods#gen_mpd "wikilink")**: writes
    the MPD for the XSG design IP core
  - **[gen_mss](XPS_Block_Class_Methods#gen_mss "wikilink")**: writes
    the MSS instantiation of the interface
    block
  - **[gen_src_files](XPS_Block_Class_Methods#gen_src_files "wikilink")**:
    generates special
    software
  - **[gen_src_main](XPS_Block_Class_Methods#gen_src_main "wikilink")**:
    generates special software
  - **[gen_ucf](XPS_Block_Class_Methods#gen_ucf "wikilink")**: adds UCF
    entries needed by the instantiation of an interface
    block
  - **[probe_bus_usage](XPS_Block_Class_Methods#probe_bus_usage "wikilink")**:
    sets flag for bus (PLB or OPB) usage