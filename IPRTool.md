# IPR Tool

## 'status' field

The [IprDetail](https://github.com/ietf-svn-conversion/datatracker/blob/c915c5f7e67361228cca915c0b46e827543bf2c3/ietf/ipr/models.py#L78) model and table has a field 'status' which isn't documented
anywhere (at least not that I've found).  Michael provided the following
information:

 * IPR status values
   * 0: Submitted and Sitting in the queue waiting for an approval
   * 1: Approved and Posted
   * 2: Rejected by the Administrator
   * 3: Removed from the list by request
