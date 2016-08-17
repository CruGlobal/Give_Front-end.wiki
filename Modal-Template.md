```
<div id="addPaymentMethodManageGiving" class="modal" tabindex="-1" role="dialog">
    <div class="modal-dialog">
        <div class="modal-content give-modal-content">
            <div class="modal-header">
                <div class="container-fluid">
                    <div class="row">
                        <div class="col-xs-12">
                            <div class="border-bottom-small">
                                <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                                <h4 class="modal-title">Add a Payment Method</h4>
                                <small>You must have at least one valid payment method to continue. Please add one below.</small>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div class="modal-body">
                <div class="container-fluid" tabindex="-1" role="dialog">
                    <div class="row">
                        <div class="col-md-12 col-xs-12">
                            <?php include('../checkout-step-2/partial-new-method.php'); ?>
                        </div>
                    </div>
                </div>
            </div>

            <div class="modal-footer">
                <div class="row">
                    <div class="col-xs-12">
                        <a class="btn btn-primary pull-right" data-dismiss="modal" data-toggle="modal" data-target="#confirmChangesManageGiving">Add and Continue</a>
                    </div>
                </div>
            </div>
        </div><!-- /.modal-content -->
    </div><!-- /.modal-dialog -->
</div><!-- /.modal -->
```

```
.modal-content.give-modal-content {
  .modal-header {
    padding-top: 30px;

    .border-bottom-small {
      margin-bottom: 0;
    }

    button.close {
      margin-right: -85px;
    }
  }

  .modal-body {
    .panel-body.bank-agreement {
      height: 150px;
      overflow-y: scroll;
    }

    // remove this selector and use hidden-sm etc
    label.account-type span[class*=hidden] {
      display: none;
    }
  }

  .modal-footer {
    padding: $gutter/2 0;
    margin-left: $gutter;
    margin-right: $gutter;
  }
}
```