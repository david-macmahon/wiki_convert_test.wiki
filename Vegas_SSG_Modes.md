As of ver
111/112

| Ext Cal/SR | Ext Blank | Ext ASR | ASR/SR1 | ssg_master_slave_sel | Notes                                                                                                                          |
| ---------- | --------- | ------- | ------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 0          | 0         | 0       | 0       | 0b01xx x100             | Master Bank Internal, SR0,SR1                                                                                                  |
| 1          | 1         | 1       | 0       | 0b01xx x101             | Slave Bank for Master internal. Currently external ASR is not available, internal SR1 will be applied to status bits in header |
| 1          | 1         | 1       | 1       | 0b01xx x101             | Master Bank External only SR0                                                                                                  |
| 1          | 1         | 1       | 1       | 0b00xx x101             | Slave Bank when Master External SR0 only                                                                                       |