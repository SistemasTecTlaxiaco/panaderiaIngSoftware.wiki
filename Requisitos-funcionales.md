RF-01 REGISTROS DE DATOS DEL USUARIO
<table>
  <tr>
    <td>RF-01</td>
    <td>Registro de datos del usuario.</td>
  </tr>
  <tr>
    <td>Objetivos asociados</td>
    <td>OBJ-02 Gestionar datos del usuario.</td>
  </tr>
  <tr>
    <td>Requisitos asociados</td>
    <td>RI-01 Información de los datos del usuario.</td>
  </tr>
  <tr>
    <td>Descripción</td>
    <td>El sistema permitirá registrar los datos correspondientes de los usuarios.</td>
  </tr>
  <tr>
    <td>Precondición</td>
    <td>Los datos del usuario aún no están en el sistema.</td>
  </tr>
  <tr>
    <td>Secuencia normal</td>
    <td>
       <table>
         <tr>
           <td>Paso</td>
           <td>Acción</td>
         </tr>
         <tr>
           <td>1</td>
           <td>Buscar el dato correspondiente dentro del sistema.</td>
         </tr>
         <tr>
           <td>2</td>
           <td>Se selecciona los datos a eliminar.</td>
         </tr>
         <tr>
           <td>3</td>
           <td>Se eliminan los datos.</td>
         </tr>
         <tr>
           <td>4</td>
           <td>Se confirma la acción.</td>
         </tr>
       </table>
   </td>
  </tr>
  <tr>
    <td>Poscondición</td>
    <td>Los datos son eliminados del sistema.</td>
  </tr>
  <tr>
    <td>Excepciones</td>
    <td>
       <table>
         <tr>
           <td>Paso</td>
           <td>Acción</td>
         </tr>
         <tr>
           <td>1</td>
           <td>El sistema manda un mensaje que los datos han sido eliminados correctamente.</td>
         </tr>
       </table>
    </td>
  </tr>

</table>