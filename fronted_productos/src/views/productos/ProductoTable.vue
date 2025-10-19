<template>
  <div class="tabla-productos">
    <Card>
      <template #title>Listado de Productos</template>
      <template #content>
        <div class="contenedor-tabla">
           <Button
            label="Generar PDF Completo"
            icon="pi pi-file-pdf"
            class="p-button-sm p-button-help"
            @click="generarPDFCompleto"
            :disabled="productos.length === 0"
          />
          <DataTable
            :value="productos"
            :loading="cargando"
            paginator
            :rows="filasPorPagina"
            :rowsPerPageOptions="[5, 10, 20, 50]"
            :totalRecords="productos.length"
            tableStyle="min-width: 50rem"
            class="p-datatable-sm"
            @page="onPage"
          >
            <Column field="id" header="ID" style="width: 10%"></Column>
            <Column field="nombre" header="Nombre" style="width: 25%"></Column>
            <Column field="descripcion" header="Descripción" style="width: 30%">
              <template #body="slotProps">
                {{ slotProps.data.descripcion || 'Sin descripción' }}
              </template>
            </Column>
            <Column field="precio" header="Precio" style="width: 15%">
              <template #body="slotProps">
                {{ formatearPrecio(slotProps.data.precio) }}
              </template>
            </Column>
            <Column header="Acciones" style="width: 20%">
              <template #body="slotProps">
                <div class="acciones-tabla">
                  <Button
                    type="button"
                    icon="pi pi-pencil"
                    class="p-button-rounded p-button-text p-button-warning"
                    v-tooltip.top="'Editar'"
                    @click="editarProducto(slotProps.data)"
                  />
                  <Button
                    type="button"
                    icon="pi pi-trash"
                    class="p-button-rounded p-button-text p-button-danger"
                    v-tooltip.top="'Eliminar'"
                    @click="confirmarEliminar(slotProps.data)"
                  />
                  <Button
                    type="button"
                    icon="pi pi-file-pdf"
                    class="p-button-rounded p-button-text p-button-info"
                    v-tooltip.top="'Generar PDF'"
                    @click="generarPDF(slotProps.data)"
                  />
               
                 
                  

                </div>
              </template>
            </Column>

            <template #empty>
              <div class="estado-vacio">
                <i class="pi pi-inbox" style="font-size: 2rem"></i>
                <p>No se encontraron productos en la DB</p>
              </div>
            </template>

            <template #loading>
              <div class="estado-cargando">
                <i class="pi pi-spinner pi-spin" style="font-size: 2rem"></i>
                <p>Cargando productos...</p>
              </div>
            </template>
          </DataTable>
        </div>

        <div class="informacion-tabla">
          <span class="p-text-secondary">
            Mostrando {{ mostrarDesde }} a {{ mostrarHasta }} de {{ productos.length }} productos
          </span>
        </div>
      </template>
    </Card>

    <!-- Dialog para Editar Producto -->
    <Dialog 
      v-model:visible="mostrarDialogEditar" 
      :style="{ width: '450px' }" 
      header="Editar Producto" 
      :modal="true"
    >
      <div class="p-fluid">
        <div class="field">
          <label for="nombre">Nombre</label>
          <InputText 
            id="nombre" 
            v-model="productoEditando.nombre" 
            required="true" 
            autofocus 
          />
        </div>
        <div class="field">
          <label for="descripcion">Descripción</label>
          <Textarea 
            id="descripcion" 
            v-model="productoEditando.descripcion" 
            rows="3" 
          />
        </div>
        <div class="field">
          <label for="precio">Precio</label>
          <InputNumber 
            id="precio" 
            v-model="productoEditando.precio" 
            mode="currency" 
            currency="MXN" 
            locale="es-MX" 
          />
        </div>
      </div>
      <template #footer>
        <Button 
          label="Cancelar" 
          icon="pi pi-times" 
          class="p-button-text" 
          @click="cerrarDialogEditar" 
        />
        <Button 
          label="Guardar" 
          icon="pi pi-check" 
          @click="guardarProducto" 
        />
      </template>
    </Dialog>

    <!-- Dialog de Confirmación para Eliminar -->
    <Dialog 
      v-model:visible="mostrarDialogEliminar" 
      :style="{ width: '450px' }" 
      header="Confirmar Eliminación" 
      :modal="true"
    >
      <div class="confirmation-content">
        <i class="pi pi-exclamation-triangle" style="font-size: 2rem; color: #f59e0b;"></i>
        <span v-if="productoEliminar">
          ¿Está seguro que desea eliminar el producto <strong>{{ productoEliminar.nombre }}</strong>?
        </span>
      </div>
      <template #footer>
        <Button 
          label="No" 
          icon="pi pi-times" 
          class="p-button-text" 
          @click="mostrarDialogEliminar = false" 
        />
        <Button 
          label="Sí" 
          icon="pi pi-check" 
          class="p-button-danger" 
          @click="eliminarProducto" 
        />
      </template>
    </Dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useProductoService } from '@/service/api'
import { useToast } from 'primevue/usetoast'
import { useConfirm } from 'primevue/useconfirm'
import jsPDF from 'jspdf'
import 'jspdf-autotable'


const { obtenerProductos, actualizarProducto, eliminarProducto: eliminarProductoAPI } = useProductoService()
const toast = useToast()

// Variables reactivas
const productos = ref([])
const cargando = ref(false)
const filasPorPagina = ref(5)
const paginaActual = ref(0)

// Variables para el diálogo de edición
const mostrarDialogEditar = ref(false)
const productoEditando = ref({})

// Variables para el diálogo de eliminación
const mostrarDialogEliminar = ref(false)
const productoEliminar = ref(null)

// Paginador desde
const mostrarDesde = computed(() => {
  if (productos.value.length === 0) return 0
  return paginaActual.value * filasPorPagina.value + 1
})

// Paginador hasta
const mostrarHasta = computed(() => {
  const hasta = (paginaActual.value + 1) * filasPorPagina.value
  return Math.min(hasta, productos.value.length)
})

// Evento de cambio de página
const onPage = (event) => {
  paginaActual.value = event.page
  filasPorPagina.value = event.rows
}

// Método para convertir el precio
const formatearPrecio = (precio) => {
  return new Intl.NumberFormat('es-MX', {
    style: 'currency',
    currency: 'MXN',
  }).format(precio || 0)
}

// Cargar productos
const cargarProductos = async () => {
  cargando.value = true
  try {
    const respuesta = await obtenerProductos()

    if (Array.isArray(respuesta)) {
      productos.value = respuesta
    } else if (respuesta && Array.isArray(respuesta.data)) {
      productos.value = respuesta.data
    } else if (respuesta && respuesta.productos && Array.isArray(respuesta.productos)) {
      productos.value = respuesta.productos
    } else if (respuesta && respuesta.items && Array.isArray(respuesta.items)) {
      productos.value = respuesta.items
    } else {
      console.error('Estructura de respuesta no reconocida:', respuesta)
      productos.value = []
    }
  } catch (error) {
    console.error('Error al cargar productos:', error)
    toast.add({
      severity: 'error',
      summary: 'Error',
      detail: 'No se pudieron cargar los productos',
      life: 3000
    })
    productos.value = []
  } finally {
    cargando.value = false
  }
}

// ==================== EDITAR PRODUCTO ====================
const editarProducto = (producto) => {
  console.log('✏️ Abriendo editor para:', producto)
  productoEditando.value = { ...producto }
  mostrarDialogEditar.value = true
}

const cerrarDialogEditar = () => {
  mostrarDialogEditar.value = false
  productoEditando.value = {}
}

const guardarProducto = async () => {
  try {
    console.log('💾 Guardando producto:', productoEditando.value)
    
    // Aquí llamas a tu API para actualizar
    // const respuesta = await actualizarProducto(productoEditando.value.id, productoEditando.value)
    
    // Actualizar en la lista local
    const index = productos.value.findIndex(p => p.id === productoEditando.value.id)
    if (index !== -1) {
      productos.value[index] = { ...productoEditando.value }
    }
    
    toast.add({
      severity: 'success',
      summary: 'Éxito',
      detail: 'Producto actualizado correctamente',
      life: 3000
    })
    
    cerrarDialogEditar()
  } catch (error) {
    console.error('Error al guardar producto:', error)
    toast.add({
      severity: 'error',
      summary: 'Error',
      detail: 'No se pudo actualizar el producto',
      life: 3000
    })
  }
}

// ==================== ELIMINAR PRODUCTO ====================
const confirmarEliminar = (producto) => {
  console.log('🗑️ Confirmando eliminación de:', producto)
  productoEliminar.value = producto
  mostrarDialogEliminar.value = true
}

const eliminarProducto = async () => {
  try {
    console.log('🗑️ Eliminando producto:', productoEliminar.value)
    
    // Aquí llamas a tu API para eliminar
    // await eliminarProductoAPI(productoEliminar.value.id)
    
    // Eliminar de la lista local
    productos.value = productos.value.filter(p => p.id !== productoEliminar.value.id)
    
    toast.add({
      severity: 'success',
      summary: 'Éxito',
      detail: 'Producto eliminado correctamente',
      life: 3000
    })
    
    mostrarDialogEliminar.value = false
    productoEliminar.value = null
  } catch (error) {
    console.error('Error al eliminar producto:', error)
    toast.add({
      severity: 'error',
      summary: 'Error',
      detail: 'No se pudo eliminar el producto',
      life: 3000
    })
  }
}




// ==================== GENERAR PDF ====================
const generarPDF = (producto) => {
  console.log('📄 Generando PDF para:', producto)

  const doc = new jsPDF({ unit: 'pt', format: 'a4' })
  const margin = 40
  let cursorY = 60



  // Título
  doc.setFontSize(18)
  doc.text('Ficha de Producto', margin, cursorY)
  cursorY += 28

  // Datos básicos
  doc.setFontSize(12)
  doc.text(`Producto: ${producto?.nombre ?? 'Sin nombre'}`, margin, cursorY)
  cursorY += 18
  doc.text(`ID: ${producto?.id ?? 'N/A'}`, margin, cursorY)
  cursorY += 18
  doc.text(`Precio: ${formatearPrecio(producto?.precio)}`, margin, cursorY)
  cursorY += 24

  // Descripción (envolviendo texto si es necesario)
  doc.setFontSize(11)
  doc.text('Descripción:', margin, cursorY)
  cursorY += 16
  const descripcion = producto?.descripcion || 'Sin descripción'
  const maxWidth = doc.internal.pageSize.getWidth() - margin * 2
  const descripcionLines = doc.splitTextToSize(descripcion, maxWidth)
  doc.text(descripcionLines, margin, cursorY)
  // Guardar archivo PDF
  const filename = `producto_${producto?.id ?? 'sin-id'}.pdf`
  doc.save(filename)

  toast.add({
    severity: 'info',
    summary: 'PDF Generado',
    detail: `Archivo descargado: ${filename}`,
    life: 3000
  })
 

}


// 📋 Generar PDF de todos los productos
const generarPDFCompleto = () => {
  const doc = new jsPDF()

  // Título
  doc.setFontSize(20)
  doc.setTextColor(40)
  doc.text('Listado de Productos', 105, 20, { align: 'center' })

  // Línea decorativa
  doc.setDrawColor(0, 123, 255)
  doc.setLineWidth(0.5)
  doc.line(20, 25, 190, 25)

  // Información de resumen
  doc.setFontSize(10)
  doc.setTextColor(100)
  doc.text(`Total de productos: ${productos.value.length}`, 20, 35)
  doc.text(`Generado: ${new Date().toLocaleString('es-MX')}`, 20, 40)

  // Preparar productos
  let posY = 50
  const margen = 20
  const anchoLinea = 170

  doc.setFontSize(9)

  productos.value.forEach((producto, index) => {
    // Verificar si necesitamos una nueva página
    if (posY > 270) {
      doc.addPage()
      posY = 20
    }

    // Fondo alternado
    if (index % 2 === 0) {
      doc.setFillColor(245, 245, 245)
      doc.rect(margen, posY - 5, anchoLinea, 20, 'F')
    }

    // Contenido
    doc.setTextColor(40)
    doc.setFont(undefined, 'bold')
    doc.text(`ID: ${producto.id}`, margen + 2, posY)

    doc.setFont(undefined, 'normal')
    doc.text(`${producto.nombre}`, margen + 20, posY)

    const descripcion = producto.descripcion || 'Sin descripción'
    const descripcionCorta = descripcion.length > 50
      ? descripcion.substring(0, 50) + '...'
      : descripcion
    doc.text(descripcionCorta, margen + 2, posY + 5)

    doc.setFont(undefined, 'bold')
    doc.text(formatearPrecio(producto.precio), margen + 150, posY, { align: 'right' })

    posY += 22
  })

  // Total
  posY += 10
  if (posY > 270) {
    doc.addPage()
    posY = 20
  }

  const total = productos.value.reduce((sum, p) => sum + (p.precio || 0), 0)
  doc.setDrawColor(0, 123, 255)
  doc.line(margen, posY - 5, margen + anchoLinea, posY - 5)

  doc.setFontSize(12)
  doc.setFont(undefined, 'bold')
  doc.text('TOTAL:', margen + 120, posY)
  doc.text(formatearPrecio(total), margen + 170, posY, { align: 'right' })

  // Pie de página en todas las páginas
  const totalPages = doc.internal.getNumberOfPages()
  for (let i = 1; i <= totalPages; i++) {
    doc.setPage(i)
    doc.setFontSize(8)
    doc.setTextColor(150)
    doc.text(
      `Página ${i} de ${totalPages}`,
      105,
      doc.internal.pageSize.height - 10,
      { align: 'center' }
    )
  }

  // Guardar PDF
  const fecha = new Date().toISOString().split('T')[0]
  doc.save(`productos_${fecha}.pdf`)

  toast.add({
    severity: 'success',
    summary: 'PDF Generado',
    detail: `Se generó el PDF con ${productos.value.length} productos`,
    life: 3000
  })
}



// ...existing code...

// Método para agregar un nuevo producto a la lista
const agregarProducto = (nuevoProducto) => {
  productos.value.unshift(nuevoProducto)
  paginaActual.value = 0
}

// Exponer métodos al componente padre
defineExpose({
  cargarProductos,
  agregarProducto
})

// Ciclo de vida
onMounted(() => {
  cargarProductos()
})
</script>

<style scoped>
.acciones-tabla {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
}

.estado-vacio,
.estado-cargando {
  text-align: center;
  padding: 2rem;
  color: #135894;
}

.informacion-tabla {
  margin-top: 1rem;
  text-align: right;
}

.field {
  margin-bottom: 1.5rem;
}

.field label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.confirmation-content {
  display: flex;
  align-items: center;
  gap: 1rem;
}
</style>