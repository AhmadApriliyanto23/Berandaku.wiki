how to use select 2 library manual setup in boostrap modal.

1. Each select element must have a unique name <br>
`<select class="data"></select>`<br>
2. declaration into javascript script<br>
`$('.data').select2({ //('.data') is name class select element <br>
            dropdownParent: $('#modal') //$('#modal') is the id modal<br>
  });`<br>