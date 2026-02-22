# Actividad2-DesarrolloDeSistemasWebII-PC
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="bootstrap.min.css">
</head>
<body>
<nav class="navbar navbar-expand-lg bg-body-tertiary">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">TiendaSara</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
            <a class="nav-link active" aria-current="page" href="index.html">Inicio</a>
            </li>
            <li class="nav-item">
            <a class="nav-link" href="#">Mejores Ofertas</a>
            </li>
            <li class="nav-item dropdown">
            <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                Categorias
            </a>
          <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="galeria.html">Ropa</a></li>
                <li><a class="dropdown-item" href="#">Muebles</a></li>
                <li><a class="dropdown-item" href="#">Joyeria</a></li>
                <li><a class="dropdown-item" href="#">Electronica</a></li>
                <li><a class="dropdown-item" href="#">Perfumes</a></li>
            </ul>
            </li>
        </ul>
        <form class="d-flex" role="Search">
            <input class="form-control me-2" type="search" placeholder="Busca tus articulos" aria-label="Search"/>
            <button class="btn btn-outline-success" type="submit">Buscar</button>
        </form>
        </div>
    </div>
    </nav>

<div class="row">

                     <div class="container mt-5">
    <h2 class="mb-4">Mi Carrito</h2>
    <div class="row">
        <div class="col-md-8">
            <table class="table align-middle">
                <thead>
                    <tr>
                        <th>Producto</th>
                        <th>Cantidad</th>
                        <th>Subtotal</th>
                        <th></th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>
                            <div class="d-flex align-items-center">
                                <img src="IMG/IMG8.jpg" class="img-fluid rounded" style="width: 80px; margin-right: 15px;">
                                <div>
                                    <p class="mb-0 fw-bold">Look de Temporada</p>
                                    <small class="text-muted">$1,099.00</small>
                                </div>
                            </div>
                        </td>
                        <td style="width: 150px;">
                            <input type="number" class="form-control" value="1" min="1">
                        </td>
                        <td>$1,099.00</td>
                        <td>
                            <button class="btn btn-outline-danger btn-sm">Eliminar</button>
                        </td>
                    </tr>
                </tbody>
            </table>
            <a href="galeria.html" class="btn btn-link text-decoration-none">← Seguir comprando</a>
        </div>

        <div class="col-md-4">
            <div class="card bg-light">
                <div class="card-body">
                    <h5 class="card-title">Resumen del pedido</h5>
                    <hr>
                    <div class="d-flex justify-content-between mb-2">
                        <span>Subtotal</span>
                        <span>$1,099.00</span>
                    </div>
                    <div class="d-flex justify-content-between mb-2">
                        <span>Envío</span>
                        <span class="text-success">Gratis</span>
                    </div>
                    <div class="d-flex justify-content-between fw-bold fs-5">
                        <span>Total</span>
                        <span>$1,099.00</span>
                    </div>
                    <button class="btn btn-primary w-100 mt-4">Proceder al pago</button>
                </div>
            </div>
        </div>
    </div>
</div>

                   
        </div>
        </div>
