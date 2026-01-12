<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ẢNH KỶ YẾU CBA2K50</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/FileSaver.js/2.0.5/FileSaver.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #1a237e 0%, #4a148c 100%);
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
        }

        /* ========== HEADER ========== */
        .header {
            background: linear-gradient(135deg, #1a237e 0%, #4a148c 100%);
            color: white;
            padding: 40px 30px 30px;
            text-align: center;
            position: relative;
        }

        .loading-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin-bottom: 25px;
        }

        .loading-dots {
            display: flex;
            gap: 8px;
            margin-bottom: 10px;
        }

        .dot {
            width: 10px;
            height: 10px;
            background: rgba(255, 255, 255, 0.7);
            border-radius: 50%;
            animation: pulse 1.5s infinite ease-in-out;
        }

        .dot:nth-child(2) {
            animation-delay: 0.2s;
        }

        .dot:nth-child(3) {
            animation-delay: 0.4s;
        }

        @keyframes pulse {
            0%, 100% { opacity: 0.3; transform: scale(0.8); }
            50% { opacity: 1; transform: scale(1.2); }
        }

        .loading-text {
            font-size: 16px;
            color: rgba(255, 255, 255, 0.9);
            font-weight: 500;
            letter-spacing: 0.5px;
        }

        .header h1 {
            font-size: 2.8rem;
            font-weight: 800;
            margin-bottom: 12px;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
            letter-spacing: 0.5px;
            background: linear-gradient(to right, #ffd700, #ffed4e);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
            margin-bottom: 30px;
            font-weight: 400;
            color: #e3f2fd;
        }

        .spinning {
            animation: spin 2s linear infinite;
        }
            
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        /* ========== FOLDER NAVIGATION ========== */
        .folder-navigation {
            background: #f8f9fa;
            padding: 20px 30px;
            border-bottom: 1px solid #e9ecef;
        }

        .folder-tabs {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .folder-tab {
            padding: 10px 20px;
            background: white;
            border: 1px solid #dee2e6;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            color: #495057;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s ease;
            user-select: none;
        }

        .folder-tab:hover {
            border-color: #4361ee;
            color: #4361ee;
        }

        .folder-tab.active {
            background: linear-gradient(135deg, #4361ee, #3a56d4);
            color: white;
            border-color: #4361ee;
            box-shadow: 0 4px 12px rgba(67, 97, 238, 0.3);
        }

        .folder-tab .folder-badge {
            background: rgba(255, 255, 255, 0.2);
            padding: 2px 8px;
            border-radius: 12px;
            font-size: 0.8rem;
            min-width: 20px;
            text-align: center;
        }

        .folder-tab:not(.active) .folder-badge {
            background: #e9ecef;
            color: #495057;
        }

        /* ========== ALBUM SECTION ========== */
        .album-section {
            padding: 30px;
        }

        /* ========== CONTROLS ========== */
        .controls-panel {
            background: linear-gradient(135deg, #f8f9fa, #e9ecef);
            border-radius: 10px;
            padding: 20px 25px;
            margin-bottom: 25px;
            border: 1px solid #dee2e6;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 15px;
        }

        .controls-left {
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .controls-right {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        /* Action Buttons */
        .action-buttons {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: all 0.3s ease;
            min-width: 160px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
        }

        .btn-select-all {
            background: #4361ee;
            color: white;
        }

        .btn-select-all:hover {
            background: #3a56d4;
        }

        .btn-deselect {
            background: #6c757d;
            color: white;
        }

        .btn-deselect:hover {
            background: #5a6268;
        }

        .btn-download-selected {
            background: linear-gradient(135deg, #4361ee, #3a56d4);
            color: white;
            font-weight: bold;
        }

        .btn-download-selected:hover {
            background: linear-gradient(135deg, #3a56d4, #2e4bc1);
            box-shadow: 0 5px 15px rgba(67, 97, 238, 0.4);
        }

        .btn-download-all {
            background: linear-gradient(135deg, #ffd700, #ffed4e);
            color: #333;
            font-weight: bold;
        }

        .btn-download-all:hover {
            background: linear-gradient(135deg, #ffc107, #ffe066);
            box-shadow: 0 5px 15px rgba(255, 193, 7, 0.4);
        }

        /* Album Container */
        .album-container {
            min-height: 400px;
            background: white;
            border-radius: 10px;
            padding: 25px;
            border: 1px solid #e9ecef;
            position: relative;
            overflow: hidden;
        }

        .loading-album {
            text-align: center;
            padding: 60px 20px;
            color: #6c757d;
            display: block;
        }

        .loading-spinner {
            width: 50px;
            height: 50px;
            border: 4px solid #e9ecef;
            border-top: 4px solid #4361ee;
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        /* Gallery */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .image-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.08);
            border: 2px solid transparent;
            position: relative;
            cursor: pointer;
            animation: fadeIn 0.3s ease forwards;
            transition: all 0.3s ease;
            opacity: 0;
            transform: translateY(20px);
        }

        .image-card.loaded {
            opacity: 1;
            transform: translateY(0);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .image-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
            border-color: #28a745;
        }

        .image-card.selected {
            border-color: #4361ee;
            box-shadow: 0 0 0 2px rgba(67, 97, 238, 0.3);
        }

        .image-checkbox {
            position: absolute;
            top: 10px;
            left: 10px;
            width: 22px;
            height: 22px;
            z-index: 10;
            cursor: pointer;
            accent-color: #28a745;
        }

        .image-preview-container {
            width: 100%;
            height: 240px;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, #f5f5f5, #e8e8e8);
        }

        .image-preview {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.3s ease;
            opacity: 0;
        }

        .image-preview.loaded {
            opacity: 1;
        }

        .image-card:hover .image-preview {
            transform: scale(1.05);
        }

        .image-info {
            padding: 12px;
            position: relative;
        }

        .image-name {
            font-weight: 600;
            color: #495057;
            font-size: 13px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            margin-bottom: 6px;
        }

        .image-size {
            font-size: 11px;
            color: #6c757d;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        /* Nút tải ảnh gốc - ĐÃ ĐỔI MÀU VÀ ICON */
        .image-download-btn {
            position: absolute;
            top: 10px;
            right: 10px;
            background: linear-gradient(135deg, #4361ee, #3a56d4);
            color: white;
            border: none;
            border-radius: 6px;
            padding: 6px 10px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 4px;
            opacity: 0;
            transform: translateY(-10px);
            transition: all 0.3s ease;
            z-index: 5;
            backdrop-filter: blur(5px);
            box-shadow: 0 2px 8px rgba(67, 97, 238, 0.4);
        }

        .image-card:hover .image-download-btn {
            opacity: 1;
            transform: translateY(0);
        }

        .image-download-btn:hover {
            background: linear-gradient(135deg, #3a56d4, #2e4bc1);
            transform: translateY(0) scale(1.1);
            box-shadow: 0 4px 12px rgba(67, 97, 238, 0.6);
        }

        .image-download-btn i {
            font-size: 10px;
        }

        .empty-gallery {
            grid-column: 1 / -1;
            text-align: center;
            padding: 60px 20px;
            color: #6c757d;
        }

        .empty-gallery i {
            font-size: 3rem;
            margin-bottom: 20px;
            opacity: 0.5;
        }

        /* ========== LIGHTBOX ========== */
        .lightbox {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.98);
            z-index: 1000;
            animation: fadeIn 0.2s ease;
        }

        .lightbox.active {
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .lightbox-content {
            max-width: 95%;
            max-height: 95%;
            position: relative;
            text-align: center;
        }

        .lightbox-img-container {
            position: relative;
            display: inline-block;
        }

        .lightbox-img {
            max-width: 100%;
            max-height: 85vh;
            border-radius: 8px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            object-fit: contain;
            background: #1a1a1a;
            opacity: 0;
            cursor: pointer;
            transition: opacity 0.3s ease;
        }

        .lightbox-img.loaded {
            opacity: 1;
        }

        .lightbox-caption {
            margin-top: 15px;
            color: white;
            font-size: 16px;
            text-align: center;
            padding: 15px;
            background: rgba(0, 0, 0, 0.8);
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        .lightbox-info {
            text-align: left;
            flex: 1;
        }

        .lightbox-actions {
            display: flex;
            gap: 10px;
        }

        /* Lightbox download button - ĐÃ ĐỔI MÀU VÀ ICON */
        .lightbox-download-btn {
            background: linear-gradient(135deg, #4361ee, #3a56d4);
            color: white;
            border: none;
            border-radius: 8px;
            padding: 10px 20px;
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 12px rgba(67, 97, 238, 0.4);
        }

        .lightbox-download-btn:hover {
            background: linear-gradient(135deg, #3a56d4, #2e4bc1);
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(67, 97, 238, 0.6);
        }

        .lightbox-close {
            position: absolute;
            top: 20px;
            right: 20px;
            background: rgba(0, 0, 0, 0.7);
            border: none;
            color: white;
            font-size: 1.8rem;
            cursor: pointer;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
            z-index: 1001;
        }

        .lightbox-close:hover {
            background: rgba(220, 53, 69, 0.9);
            transform: scale(1.1);
        }

        .lightbox-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background: rgba(0, 0, 0, 0.7);
            border: none;
            color: white;
            font-size: 2rem;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }

        .lightbox-nav:hover {
            background: rgba(67, 97, 238, 0.9);
            transform: translateY(-50%) scale(1.1);
        }

        .lightbox-prev {
            left: 30px;
        }

        .lightbox-next {
            right: 30px;
        }

        /* Message Styles */
        .message {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4361ee, #3a56d4);
            color: white;
            padding: 15px 20px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            gap: 10px;
            z-index: 1001;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
            animation: slideIn 0.3s ease;
            border-left: 4px solid #ffd700;
        }

        .message-warning {
            background: linear-gradient(135deg, #ffc107, #ffca2c);
            color: #333;
        }

        .message-info {
            background: linear-gradient(135deg, #17a2b8, #2ab7ca);
        }

        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        @keyframes slideOut {
            from { transform: translateX(0); opacity: 1; }
            to { transform: translateX(100%); opacity: 0; }
        }

        /* Image counter */
        .image-counter {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4361ee, #3a56d4);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 600;
            z-index: 999;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
            backdrop-filter: blur(10px);
        }

        /* Progress Bar */
        .progress-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 2000;
        }

        .progress-overlay.active {
            display: flex;
        }

        .progress-container {
            background: white;
            padding: 30px;
            border-radius: 10px;
            width: 90%;
            max-width: 500px;
            text-align: center;
        }

        .progress-title {
            margin-bottom: 20px;
            color: #333;
            font-size: 18px;
            font-weight: 600;
        }

        .progress-bar {
            width: 100%;
            height: 20px;
            background: #f0f0f0;
            border-radius: 10px;
            overflow: hidden;
            margin-bottom: 10px;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #4361ee, #3a56d4);
            width: 0%;
            transition: width 0.3s ease;
        }

        .progress-text {
            color: #666;
            font-size: 14px;
        }

        /* Responsive */
        @media (max-width: 1200px) {
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            }
        }

        @media (max-width: 992px) {
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            }
            
            .image-preview-container {
                height: 160px;
            }
        }

        @media (max-width: 768px) {
            .container {
                border-radius: 8px;
            }
            
            .header {
                padding: 30px 20px 20px;
            }
            
            .header h1 {
                font-size: 2rem;
            }
            
            .subtitle {
                font-size: 1rem;
            }
            
            .album-section {
                padding: 20px;
            }
            
            .controls-panel {
                flex-direction: column;
                gap: 15px;
                align-items: stretch;
            }
            
            .controls-left,
            .controls-right {
                flex-wrap: wrap;
                justify-content: center;
                gap: 10px;
            }
            
            .action-buttons {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .btn {
                min-width: 140px;
                flex: 1;
            }
            
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
                gap: 12px;
            }
            
            .image-preview-container {
                height: 140px;
            }
            
            .lightbox-nav {
                width: 40px;
                height: 40px;
                font-size: 1.5rem;
            }
            
            .lightbox-prev {
                left: 10px;
            }
            
            .lightbox-next {
                right: 10px;
            }
            
            .lightbox-caption {
                flex-direction: column;
                gap: 10px;
                text-align: center;
            }
            
            .lightbox-info {
                text-align: center;
            }
            
            .image-download-btn {
                opacity: 1;
                transform: translateY(0);
                font-size: 10px;
                padding: 5px 8px;
            }
        }

        @media (max-width: 576px) {
            body {
                padding: 10px;
            }
            
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
                gap: 10px;
            }
            
            .image-preview-container {
                height: 120px;
            }
            
            .controls-panel {
                padding: 15px;
            }
            
            .btn {
                padding: 10px 15px;
                min-width: 120px;
                font-size: 14px;
            }
            
            .lightbox-caption {
                font-size: 14px;
                padding: 10px;
            }
            
            .lightbox-download-btn {
                padding: 8px 16px;
                font-size: 13px;
            }
            
            .image-counter {
                bottom: 10px;
                right: 10px;
                font-size: 11px;
                padding: 6px 12px;
            }
        }

        @media (max-width: 480px) {
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
            }
            
            .image-preview-container {
                height: 110px;
            }
            
            .image-info {
                padding: 8px;
            }
            
            .image-name {
                font-size: 12px;
            }
            
            .image-size {
                font-size: 10px;
            }
        }
    </style>
</head>
<body>
    <!-- Progress Overlay -->
    <div class="progress-overlay" id="progress-overlay">
        <div class="progress-container">
            <div class="progress-title" id="progress-title">Đang tải ảnh...</div>
            <div class="progress-bar">
                <div class="progress-fill" id="progress-fill"></div>
            </div>
            <div class="progress-text" id="progress-text">0%</div>
        </div>
    </div>

    <!-- Lightbox -->
    <div class="lightbox" id="lightbox">
        <button class="lightbox-close" onclick="closeLightbox()">
            <i class="fas fa-times"></i>
        </button>
        <button class="lightbox-nav lightbox-prev" onclick="changeLightboxImage(-1)">
            <i class="fas fa-chevron-left"></i>
        </button>
        <div class="lightbox-content">
            <div class="lightbox-img-container">
                <img class="lightbox-img" id="lightbox-img" src="" alt="">
            </div>
            <div class="lightbox-caption" id="lightbox-caption">
                <div class="lightbox-info" id="lightbox-info"></div>
                <div class="lightbox-actions">
                    <button class="lightbox-download-btn" id="lightbox-download-btn" onclick="downloadOriginalQualityImage(currentLightboxIndex)">
                        <i class="fas fa-download"></i>
                        <span>Tải ảnh</span>
                    </button>
                </div>
            </div>
        </div>
        <button class="lightbox-nav lightbox-next" onclick="changeLightboxImage(1)">
            <i class="fas fa-chevron-right"></i>
        </button>
    </div>

    <!-- Image Counter -->
    <div class="image-counter" id="image-counter" style="display: none;">
        <i class="fas fa-images"></i>
        <span id="counter-text">Đang tải...</span>
    </div>

    <div class="container">
        <!-- Phần 1: Tiêu đề và thông tin -->
        <div class="header">
            <div class="loading-section">
                <div class="loading-dots">
                    <div class="dot"></div>
                    <div class="dot"></div>
                    <div class="dot"></div>
                </div>
                <p class="loading-text">Đang tải ảnh...</p>
            </div>

            <h1>ẢNH KỶ YẾU CBA2K50</h1>

            <div class="system-status">
                <div class="status-item">
                    <span class="sort-indicator">
                    </span>
                </div>
            </div>
        </div>

        <!-- Phần 2: Điều hướng thư mục -->
        <div class="folder-navigation">
            <div class="folder-tabs" id="folder-tabs">
                <!-- Folder tabs sẽ được tạo tự động -->
            </div>
        </div>

        <!-- Phần 3: Album ảnh -->
        <div class="album-section">
            <!-- Controls Panel - 1 hàng -->
            <div class="controls-panel">
                <div class="controls-left">
                    <div class="control-group">
                        <button class="btn btn-select-all" onclick="selectAllImages()">
                            <i class="fas fa-check-square"></i> Chọn tất cả
                        </button>
                    </div>
                    
                    <div class="control-group">
                        <button class="btn btn-deselect" onclick="deselectAllImages()">
                            <i class="fas fa-square"></i> Bỏ chọn
                        </button>
                    </div>
                </div>
                
                <div class="controls-right">
                    <div class="action-buttons">
                        <button class="btn btn-download-selected" onclick="downloadSelectedOriginalImages()">
                            <i class="fas fa-download"></i> Tải ảnh đã chọn
                        </button>
                        
                        <button class="btn btn-download-all" onclick="downloadAllOriginalImages()">
                            <i class="fas fa-cloud-download-alt"></i> Tải tất cả ảnh
                    </div>
                </div>
            </div>

            <!-- Album ảnh -->
            <div class="album-container">
                <div class="loading-album" id="loading-album">
                    <div class="loading-spinner"></div>
                    <p>Đang tải ảnh...</p>
                    <p id="loading-detail" style="font-size: 14px; margin-top: 10px;"></p>
                </div>
                <div class="gallery" id="gallery">
                    <!-- Ảnh sẽ được thêm vào đây cùng lúc -->
                </div>
            </div>
        </div>
    </div>

    <script>
        // ========== CẤU HÌNH TỐI ƯU ==========
        const GOOGLE_DRIVE_FOLDERS = [
            {
                id: "1j1AtT6QNCgBcogacMHji5sQLsEdPKVpz",
                name: "Folder 1"
            },
            {
                id: "1qtQpy-E6-p72DB38-hjRMS9xmCQ6P5X1",
                name: "Folder 2"
            },
            {
                id: "17sEGxJgyIws3Hfg6ur_qvGY86kb1GoLd",
                name: "Folder 3"
            }
        ];

        const GOOGLE_API_KEY = "AIzaSyBXDzWUU-ScvUqDeBKBTSge64zJozeIa44";
        
        // Cấu hình tối ưu cho 1400 ảnh
        const MAX_IMAGES_PER_FOLDER = 1400;
        const IMAGES_PER_PAGE = 1000; // Google Drive API limit
        const MAX_CONCURRENT_IMAGE_LOADS = 15;
        const THUMBNAIL_QUALITY = 250; // Giảm chất lượng để tải nhanh
        const CACHE_DURATION = 1000 * 60 * 60 * 24; // Cache 24 giờ

        // Biến toàn cục
        let foldersData = {};
        let currentFolderIndex = 0;
        let images = [];
        let selectedImages = new Set();
        let currentLightboxIndex = -1;
        let imageCache = new Map();
        let loadingQueue = [];
        let processingQueue = false;
        let loadedImagesCount = 0;
        let totalImagesCount = 0;

        // ========== HÀM KHỞI TẠO ==========
        document.addEventListener('DOMContentLoaded', function() {
            console.log('🚀 Hệ thống tải ảnh đang khởi động...');
            
            // Khởi tạo folder tabs
            createFolderTabs();
            
            // Tải ảnh từ folder đầu tiên
            loadAllImagesFromDrive(0);
            
            // Thêm event listener cho phím
            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    closeLightbox();
                } else if (e.key === 'ArrowLeft') {
                    changeLightboxImage(-1);
                } else if (e.key === 'ArrowRight') {
                    changeLightboxImage(1);
                } else if (e.key === 'd' || e.key === 'D') {
                    if (currentLightboxIndex !== -1) {
                        downloadOriginalQualityImage(currentLightboxIndex);
                    }
                }
            });
            
            // Hiển thị thông báo chất lượng
            setTimeout(() => {
                showMessage('🎯 Hệ thống đảm bảo tải ảnh chất lượng cao', 'success');
            }, 1500);
        });

        // ========== QUẢN LÝ FOLDER ==========
        function createFolderTabs() {
            const folderTabsContainer = document.getElementById('folder-tabs');
            folderTabsContainer.innerHTML = '';
            
            GOOGLE_DRIVE_FOLDERS.forEach((folder, index) => {
                const tab = document.createElement('div');
                tab.className = `folder-tab ${index === currentFolderIndex ? 'active' : ''}`;
                tab.innerHTML = `
                    <i class="fas fa-folder${index === currentFolderIndex ? '-open' : ''}"></i>
                    <span>${folder.name}</span>
                    <span class="folder-badge" id="folder-badge-${index}">0</span>
                `;
                tab.onclick = () => switchFolder(index);
                folderTabsContainer.appendChild(tab);
            });
        }

        function switchFolder(folderIndex) {
            if (folderIndex === currentFolderIndex) return;
            
            // Cập nhật tab active
            const tabs = document.querySelectorAll('.folder-tab');
            tabs[currentFolderIndex].classList.remove('active');
            tabs[currentFolderIndex].querySelector('i').className = 'fas fa-folder';
            
            currentFolderIndex = folderIndex;
            tabs[folderIndex].classList.add('active');
            tabs[folderIndex].querySelector('i').className = 'fas fa-folder-open';
            
            // Hiển thị ảnh của folder mới
            if (foldersData[folderIndex]) {
                images = foldersData[folderIndex];
                renderAllImages();
            } else {
                images = [];
                showLoading(true);
                loadAllImagesFromDrive(folderIndex);
            }
            
            selectedImages.clear();
        }

        // ========== TẢI TẤT CẢ 1400 ẢNH ==========
        async function loadAllImagesFromDrive(folderIndex) {
            showLoading(true);
            
            try {
                console.log(`📂 Đang tải tối đa ${MAX_IMAGES_PER_FOLDER} ảnh từ folder: ${GOOGLE_DRIVE_FOLDERS[folderIndex].name}`);
                
                const folderId = GOOGLE_DRIVE_FOLDERS[folderIndex].id;
                const allImages = await getAllImagesWithPagination(folderId);
                
                if (allImages.length > 0) {
                    const imagesWithFolder = allImages.map(img => ({
                        ...img,
                        folderId: folderId,
                        folderName: GOOGLE_DRIVE_FOLDERS[folderIndex].name,
                        folderIndex: folderIndex,
                        isOriginal: true
                    }));
                    
                    foldersData[folderIndex] = imagesWithFolder;
                    
                    // Cập nhật số lượng ảnh trên tab
                    const folderBadge = document.getElementById(`folder-badge-${folderIndex}`);
                    if (folderBadge) {
                        folderBadge.textContent = imagesWithFolder.length;
                    }
                    
                    // Nếu đây là folder đang hiển thị
                    if (folderIndex === currentFolderIndex) {
                        images = foldersData[folderIndex];
                        
                        // Giới hạn tối đa 1400 ảnh
                        if (images.length > MAX_IMAGES_PER_FOLDER) {
                            images = images.slice(0, MAX_IMAGES_PER_FOLDER);
                            showMessage(`⚠️  Hiển thị ${MAX_IMAGES_PER_FOLDER} ảnh đầu tiên (tổng: ${imagesWithFolder.length} ảnh)`, 'info');
                        }
                        
                        showMessage(`✅ Đã tải ${images.length} ảnh từ ${GOOGLE_DRIVE_FOLDERS[folderIndex].name}`, 'success');
                        renderAllImages();
                    }
                } else {
                    createSampleImagesForFolder(folderIndex);
                }
                
            } catch (error) {
                console.error('❌ Lỗi tải ảnh:', error);
                createSampleImagesForFolder(folderIndex);
                showMessage(`⚠️  Lỗi kết nối. Đang hiển thị ảnh mẫu.`, 'warning');
            } finally {
                showLoading(false);
            }
        }

        async function getAllImagesWithPagination(folderId) {
            try {
                // Kiểm tra cache
                const cacheKey = `folder_${folderId}_1400`;
                const cached = localStorage.getItem(cacheKey);
                const now = Date.now();
                
                if (cached) {
                    const cacheData = JSON.parse(cached);
                    if (now - cacheData.timestamp < CACHE_DURATION) {
                        console.log('📦 Sử dụng cache folder 1400 ảnh');
                        return cacheData.data;
                    }
                }
                
                console.log('🔄 Bắt đầu tải ảnh...');
                let allImages = [];
                let pageToken = null;
                let pageCount = 0;
                const maxPages = Math.ceil(MAX_IMAGES_PER_FOLDER / IMAGES_PER_PAGE);
                
                do {
                    pageCount++;
                    console.log(`📄 Đang tải trang ${pageCount}...`);
                    
                    const pageData = await getImagesPage(folderId, pageToken);
                    allImages = allImages.concat(pageData.images);
                    pageToken = pageData.nextPageToken;
                    
                    // Cập nhật loading detail
                    updateLoadingDetail(`Đang tải trang ${pageCount}: ${allImages.length} ảnh`);
                    
                } while (pageToken && pageCount < maxPages && allImages.length < MAX_IMAGES_PER_FOLDER);
                
                console.log(`✅ Đã tải tổng cộng ${allImages.length} ảnh`);
                
                // Lưu vào cache
                localStorage.setItem(cacheKey, JSON.stringify({
                    timestamp: now,
                    data: allImages
                }));
                
                return allImages.slice(0, MAX_IMAGES_PER_FOLDER);
                
            } catch (error) {
                console.error(`Lỗi tải folder ${folderId}:`, error);
                return [];
            }
        }

        async function getImagesPage(folderId, pageToken = null) {
            try {
                const apiUrl = `https://www.googleapis.com/drive/v3/files`;
                const params = {
                    q: `'${folderId}' in parents and mimeType contains 'image/' and trashed = false`,
                    fields: 'files(id, name, size, webViewLink, imageMediaMetadata, originalFilename), nextPageToken',
                    key: GOOGLE_API_KEY,
                    pageSize: IMAGES_PER_PAGE,
                    orderBy: 'name'
                };
                
                if (pageToken) {
                    params.pageToken = pageToken;
                }
                
                const controller = new AbortController();
                const timeoutId = setTimeout(() => controller.abort(), 20000);
                
                const response = await fetch(`${apiUrl}?${new URLSearchParams(params)}`, {
                    signal: controller.signal
                });
                
                clearTimeout(timeoutId);
                
                if (!response.ok) {
                    throw new Error(`Google Drive API error: ${response.status}`);
                }
                
                const data = await response.json();
                
                const images = data.files ? data.files.map(file => {
                    const originalDownloadUrl = `https://drive.google.com/uc?export=download&id=${file.id}&confirm=t`;
                    
                    return {
                        id: file.id,
                        name: file.originalFilename || file.name,
                        viewUrl: file.webViewLink || `https://drive.google.com/file/d/${file.id}/view`,
                        downloadUrl: originalDownloadUrl,
                        thumbnailUrl: `https://drive.google.com/thumbnail?id=${file.id}&sz=w${THUMBNAIL_QUALITY}`,
                        previewUrl: `https://drive.google.com/thumbnail?id=${file.id}&sz=w800`,
                        highQualityUrl: `https://drive.google.com/thumbnail?id=${file.id}&sz=w2000`,
                        originalUrl: originalDownloadUrl,
                        size: file.size || 0,
                        type: 'drive',
                        mimeType: 'image/jpeg',
                        dimensions: file.imageMediaMetadata ? 
                            `${file.imageMediaMetadata.width}x${file.imageMediaMetadata.height}` : 'Unknown'
                    };
                }) : [];
                
                return {
                    images: images,
                    nextPageToken: data.nextPageToken || null
                };
                
            } catch (error) {
                console.error(`Lỗi tải trang folder ${folderId}:`, error);
                return { images: [], nextPageToken: null };
            }
        }

        function updateLoadingDetail(text) {
            const loadingDetail = document.getElementById('loading-detail');
            if (loadingDetail) {
                loadingDetail.textContent = text;
            }
        }

        // ========== HIỂN THỊ TẤT CẢ 1400 ẢNH CÙNG LÚC ==========
        function renderAllImages() {
            const gallery = document.getElementById('gallery');
            
            if (!images || images.length === 0) {
                gallery.innerHTML = `
                    <div class="empty-gallery">
                        <i class="fas fa-images"></i>
                        <h3>Không có ảnh nào trong thư mục này</h3>
                        <p>Vui lòng kiểm tra kết nối Google Drive hoặc thử lại sau</p>
                    </div>
                `;
                return;
            }
            
            // Hiển thị image counter
            const imageCounter = document.getElementById('image-counter');
            imageCounter.style.display = 'flex';
            
            // Reset counter
            loadedImagesCount = 0;
            totalImagesCount = images.length;
            
            // Xóa gallery cũ
            gallery.innerHTML = '';
            
            console.log(`🖼️ Bắt đầu render ${totalImagesCount} ảnh...`);
            
            // Tạo tất cả image cards cùng lúc
            const fragment = document.createDocumentFragment();
            
            images.forEach((image, index) => {
                const imageCard = createOptimizedImageCard(image, index);
                fragment.appendChild(imageCard);
            });
            
            gallery.appendChild(fragment);
            
            // Hiển thị tất cả cards (với placeholder)
            const allCards = gallery.querySelectorAll('.image-card');
            allCards.forEach((card, index) => {
                setTimeout(() => {
                    card.classList.add('loaded');
                }, index * 10); // Stagger animation
            });
            
            // Bắt đầu tải ảnh background
            setTimeout(() => {
                startLoadingAllImages();
            }, 100);
        }

        function createOptimizedImageCard(image, index) {
            const div = document.createElement('div');
            div.className = `image-card`;
            div.dataset.index = index;
            div.dataset.imageId = image.id;
            
            // Tạo màu placeholder từ hash của tên ảnh
            const hue = Array.from(image.id).reduce((acc, char) => acc + char.charCodeAt(0), 0) % 360;
            const placeholderColor = `hsl(${hue}, 60%, 85%)`;
            
            div.innerHTML = `
                <input type="checkbox" class="image-checkbox" 
                       onclick="toggleImageSelection(event, ${index})">
                <div class="image-preview-container" style="background: ${placeholderColor};">
                    <img class="image-preview" 
                         data-src="${image.thumbnailUrl}"
                         alt="${image.name}"
                         loading="lazy">
                    <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);">
                        <i class="fas fa-spinner fa-spin" style="font-size: 1.2rem; color: rgba(0,0,0,0.3);"></i>
                    </div>
                </div>
                <button class="image-download-btn" onclick="downloadOriginalQualityImage(${index}, event)">
                    <i class="fas fa-download"></i>
                    <span>Tải ảnh</span>
                </button>
                <div class="image-info">
                    <div class="image-name" title="${image.name}">
                        ${truncateFilename(image.name, 20)}
                        <span class="original-quality-badge" style="font-size: 9px; padding: 1px 4px; margin-left: 3px; background: #4361ee; color: white;">GỐC</span>
                    </div>
                    <div class="image-size">
                        <i class="fas fa-hdd" style="color: #4361ee;"></i> ${formatFileSize(image.size)}
                    </div>
                </div>
            `;
            
            div.onclick = (e) => {
                if (e.target.type !== 'checkbox') {
                    openLightbox(index);
                }
            };
            
            return div;
        }

        function truncateFilename(filename, maxLength) {
            if (filename.length <= maxLength) return filename;
            const extension = filename.split('.').pop();
            const nameWithoutExt = filename.slice(0, -(extension.length + 1));
            const truncatedName = nameWithoutExt.slice(0, maxLength - extension.length - 3);
            return `${truncatedName}...${extension}`;
        }

        function startLoadingAllImages() {
            // Tạo hàng đợi tải ảnh
            loadingQueue = [];
            
            images.forEach((image, index) => {
                loadingQueue.push({
                    image: image,
                    index: index
                });
            });
            
            // Bắt đầu xử lý hàng đợi
            processImageQueue();
        }

        async function processImageQueue() {
            if (processingQueue || loadingQueue.length === 0) return;
            
            processingQueue = true;
            
            // Lấy một nhóm ảnh để tải đồng thời
            const batch = loadingQueue.splice(0, MAX_CONCURRENT_IMAGE_LOADS);
            
            try {
                // Tải tất cả ảnh trong batch cùng lúc
                const promises = batch.map(async (item) => {
                    try {
                        await loadSingleImageOptimized(item.image, item.index);
                    } catch (error) {
                        console.error(`Lỗi tải ảnh ${item.image.name}:`, error);
                    }
                });
                
                await Promise.allSettled(promises);
                
                // Cập nhật counter
                updateImageCounter();
                
            } catch (error) {
                console.error('Lỗi xử lý batch ảnh:', error);
            } finally {
                processingQueue = false;
                
                // Tiếp tục với batch tiếp theo
                if (loadingQueue.length > 0) {
                    setTimeout(() => processImageQueue(), 50);
                } else {
                    showMessage(`✅ Đã tải xong ${totalImagesCount} ảnh!`, 'success');
                }
            }
        }

        async function loadSingleImageOptimized(image, index) {
            return new Promise((resolve, reject) => {
                const imgElement = document.querySelector(`.image-card[data-index="${index}"] .image-preview`);
                if (!imgElement) {
                    reject(new Error('Không tìm thấy element ảnh'));
                    return;
                }
                
                // Kiểm tra cache memory
                const cacheKey = `img_${image.id}_${THUMBNAIL_QUALITY}`;
                if (imageCache.has(cacheKey)) {
                    imgElement.src = imageCache.get(cacheKey);
                    imgElement.classList.add('loaded');
                    
                    // Ẩn spinner
                    const spinner = imgElement.parentElement.querySelector('.fa-spinner');
                    if (spinner) {
                        spinner.style.display = 'none';
                    }
                    
                    loadedImagesCount++;
                    resolve();
                    return;
                }
                
                // Kiểm tra cache sessionStorage
                const cached = sessionStorage.getItem(cacheKey);
                if (cached) {
                    const cacheData = JSON.parse(cached);
                    if (Date.now() - cacheData.timestamp < CACHE_DURATION) {
                        imgElement.src = cacheData.data;
                        imgElement.classList.add('loaded');
                        
                        // Ẩn spinner
                        const spinner = imgElement.parentElement.querySelector('.fa-spinner');
                        if (spinner) {
                            spinner.style.display = 'none';
                        }
                        
                        // Lưu vào memory cache
                        imageCache.set(cacheKey, cacheData.data);
                        
                        loadedImagesCount++;
                        resolve();
                        return;
                    }
                }
                
                // Tải ảnh mới với timeout
                const timeoutId = setTimeout(() => {
                    imgElement.onerror = null;
                    reject(new Error('Timeout loading image'));
                }, 10000);
                
                imgElement.onload = () => {
                    clearTimeout(timeoutId);
                    imgElement.classList.add('loaded');
                    
                    // Ẩn spinner
                    const spinner = imgElement.parentElement.querySelector('.fa-spinner');
                    if (spinner) {
                        spinner.style.display = 'none';
                    }
                    
                    // Lưu vào cache
                    imageCache.set(cacheKey, image.thumbnailUrl);
                    sessionStorage.setItem(cacheKey, JSON.stringify({
                        timestamp: Date.now(),
                        data: image.thumbnailUrl
                    }));
                    
                    loadedImagesCount++;
                    resolve();
                };
                
                imgElement.onerror = () => {
                    clearTimeout(timeoutId);
                    console.error(`Không thể tải ảnh: ${image.name}`);
                    
                    // Hiển thị placeholder thay thế
                    const hue = Array.from(image.id).reduce((acc, char) => acc + char.charCodeAt(0), 0) % 360;
                    const placeholderColor = `hsl(${hue}, 60%, 85%)`;
                    imgElement.parentElement.style.background = placeholderColor;
                    
                    const spinner = imgElement.parentElement.querySelector('.fa-spinner');
                    if (spinner) {
                        spinner.style.display = 'none';
                    }
                    
                    loadedImagesCount++;
                    resolve();
                };
                
                imgElement.src = image.thumbnailUrl;
            });
        }

        function updateImageCounter() {
            const counterText = document.getElementById('counter-text');
            counterText.textContent = `Đã tải ${loadedImagesCount}/${totalImagesCount} ảnh`;
        }

        // ========== LIGHTBOX ==========
        function openLightbox(index) {
            if (index < 0 || index >= images.length) return;
            
            currentLightboxIndex = index;
            const image = images[index];
            const lightbox = document.getElementById('lightbox');
            const lightboxImg = document.getElementById('lightbox-img');
            const lightboxInfo = document.getElementById('lightbox-info');
            const downloadBtn = document.getElementById('lightbox-download-btn');
            
            lightbox.classList.add('active');
            document.body.style.overflow = 'hidden';
            
            // Hiển thị thông tin - ĐÃ ĐỔI MÀU VÀ ICON
            lightboxInfo.innerHTML = `
                <strong style="color: #4361ee;">${image.name}</strong><br>
                <small style="color: #ccc;">
                    <i class="fas fa-expand-arrows-alt"></i> ${image.dimensions || 'Unknown'} • 
                    <i class="fas fa-hdd"></i> ${formatFileSize(image.size)} • 
                    <i class="fas fa-folder"></i> ${image.folderName || 'Folder ' + image.folderIndex}<br>
                    <span class="original-quality-badge" style="margin-top: 5px; display: inline-block; background: #4361ee; padding: 2px 8px; border-radius: 4px;">
                        <i class="fas fa-download"></i> CHẤT LƯỢNG GỐC 100%
                    </span>
                </small>
            `;
            
            downloadBtn.onclick = () => downloadOriginalQualityImage(index);
            
            // Hiển thị preview trước
            lightboxImg.classList.remove('loaded');
            lightboxImg.src = image.previewUrl;
            lightboxImg.onload = () => {
                lightboxImg.classList.add('loaded');
                
                // Tải ảnh chất lượng cao trong background
                const highQualityImg = new Image();
                highQualityImg.onload = () => {
                    lightboxImg.src = image.highQualityUrl;
                };
                highQualityImg.src = image.highQualityUrl;
            };
        }

        function closeLightbox() {
            const lightbox = document.getElementById('lightbox');
            const lightboxImg = document.getElementById('lightbox-img');
            
            lightbox.classList.remove('active');
            document.body.style.overflow = 'auto';
            currentLightboxIndex = -1;
            
            lightboxImg.src = '';
            lightboxImg.classList.remove('loaded');
        }

        function changeLightboxImage(direction) {
            if (currentLightboxIndex === -1) return;
            
            let newIndex = currentLightboxIndex + direction;
            
            if (newIndex < 0) {
                newIndex = images.length - 1;
            } else if (newIndex >= images.length) {
                newIndex = 0;
            }
            
            openLightbox(newIndex);
        }

        // ========== TẢI ẢNH GỐC (ĐÃ SỬA LỖI) ==========
        async function downloadOriginalQualityImage(index, event = null) {
            if (event) event.stopPropagation();
            
            if (index < 0 || index >= images.length) return;
            
            const image = images[index];
            
            showMessage(`🚀 Đang bắt đầu tải ảnh: ${image.name}`, 'info');
            
            try {
                const link = document.createElement('a');
                link.href = image.originalUrl;
                link.download = image.name;
                link.style.display = 'none';
                document.body.appendChild(link);
                
                // Trigger download
                link.click();
                
                // Dọn dẹp sau 1 giây
                setTimeout(() => {
                    if (link.parentNode) {
                        document.body.removeChild(link);
                    }
                    showMessage(`✅ Đã bắt đầu tải ảnh: ${image.name}`, 'success');
                }, 100);
                
            } catch (error) {
                console.error('❌ Lỗi tải ảnh:', error);
                
                // Fallback: mở trong tab mới
                try {
                    window.open(image.originalUrl, '_blank');
                    showMessage(`✅ Đã mở ảnh trong tab mới: ${image.name}`, 'success');
                } catch (fallbackError) {
                    console.error('❌ Lỗi fallback:', fallbackError);
                    showMessage(`⚠️  Không thể tải ảnh. Vui lòng thử lại sau.`, 'warning');
                }
            }
        }

        // ========== PROGRESS OVERLAY FUNCTIONS ==========
        function showProgressOverlay(title) {
            const overlay = document.getElementById('progress-overlay');
            const titleEl = document.getElementById('progress-title');
            const fillEl = document.getElementById('progress-fill');
            const textEl = document.getElementById('progress-text');
            
            titleEl.textContent = title || 'Đang tải...';
            fillEl.style.width = '0%';
            textEl.textContent = '0%';
            
            overlay.classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function hideProgressOverlay() {
            const overlay = document.getElementById('progress-overlay');
            overlay.classList.remove('active');
            document.body.style.overflow = 'auto';
        }

        function updateProgress(percentage, text) {
            const fillEl = document.getElementById('progress-fill');
            const textEl = document.getElementById('progress-text');
            
            fillEl.style.width = percentage + '%';
            textEl.textContent = text || percentage + '%';
        }

        // ========== UTILITY FUNCTIONS ==========
        function showLoading(show) {
            const loadingAlbum = document.getElementById('loading-album');
            const gallery = document.getElementById('gallery');
            
            if (show) {
                loadingAlbum.style.display = 'block';
                gallery.style.display = 'none';
            } else {
                loadingAlbum.style.display = 'none';
                gallery.style.display = 'grid';
            }
        }

        function showMessage(message, type = 'info') {
            const oldMessages = document.querySelectorAll('.message');
            oldMessages.forEach(msg => msg.remove());
            
            const messageEl = document.createElement('div');
            messageEl.className = `message message-${type}`;
            
            const icon = type === 'success' ? 'check-circle' : 
                        type === 'warning' ? 'exclamation-triangle' : 'info-circle';
            
            messageEl.innerHTML = `
                <i class="fas fa-${icon}"></i>
                <span>${message}</span>
            `;
            
            document.body.appendChild(messageEl);
            
            setTimeout(() => {
                if (messageEl.parentNode) {
                    messageEl.style.animation = 'slideOut 0.3s ease forwards';
                    setTimeout(() => {
                        if (messageEl.parentNode) {
                            document.body.removeChild(messageEl);
                        }
                    }, 300);
                }
            }, 5000);
        }

        function formatFileSize(bytes) {
            if (!bytes || bytes === 0) return '0 KB';
            const k = 1024;
            const sizes = ['Bytes', 'KB', 'MB', 'GB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
        }

        // ========== SAMPLE IMAGES ==========
        function createSampleImagesForFolder(folderIndex) {
            const folderName = GOOGLE_DRIVE_FOLDERS[folderIndex].name;
            const sampleImages = [];
            
            // Tạo 20 ảnh mẫu
            for (let i = 1; i <= 20; i++) {
                sampleImages.push({
                    id: `sample_${folderIndex}_${i}`,
                    name: `${folderName}_${String(i).padStart(3, '0')}.jpg`,
                    viewUrl: '#',
                    downloadUrl: '#',
                    thumbnailUrl: `https://images.unsplash.com/photo-1523059623039-a9ed027e7fad?w=${THUMBNAIL_QUALITY}&h=${Math.round(THUMBNAIL_QUALITY*0.75)}&fit=crop&${i}`,
                    previewUrl: 'https://images.unsplash.com/photo-1523059623039-a9ed027e7fad?w=800&h=600&fit=crop',
                    highQualityUrl: 'https://images.unsplash.com/photo-1523059623039-a9ed027e7fad?w=2000&h=1500&fit=crop',
                    originalUrl: '#',
                    size: 7600000,
                    type: 'sample',
                    folderId: GOOGLE_DRIVE_FOLDERS[folderIndex].id,
                    folderName: folderName,
                    folderIndex: folderIndex,
                    isOriginal: true,
                    dimensions: '1920x1080'
                });
            }
            
            foldersData[folderIndex] = sampleImages;
            
            const folderBadge = document.getElementById(`folder-badge-${folderIndex}`);
            if (folderBadge) {
                folderBadge.textContent = sampleImages.length;
            }
            
            if (folderIndex === currentFolderIndex) {
                images = sampleImages;
                renderAllImages();
            }
        }

        // ========== SELECTION FUNCTIONS ==========
        function toggleImageSelection(event, index) {
            event.stopPropagation();
            if (selectedImages.has(index)) {
                selectedImages.delete(index);
            } else {
                selectedImages.add(index);
            }
            
            const gallery = document.getElementById('gallery');
            const imageCards = gallery.getElementsByClassName('image-card');
            if (imageCards[index]) {
                if (selectedImages.has(index)) {
                    imageCards[index].classList.add('selected');
                } else {
                    imageCards[index].classList.remove('selected');
                }
            }
        }

        function selectAllImages() {
            for (let i = 0; i < images.length; i++) {
                selectedImages.add(i);
            }
            
            const gallery = document.getElementById('gallery');
            const imageCards = gallery.getElementsByClassName('image-card');
            for (let i = 0; i < Math.min(imageCards.length, images.length); i++) {
                imageCards[i].classList.add('selected');
                const checkbox = imageCards[i].querySelector('.image-checkbox');
                if (checkbox) checkbox.checked = true;
            }
            
            showMessage(`✅ Đã chọn tất cả ${images.length} ảnh`, 'success');
        }

        function deselectAllImages() {
            selectedImages.clear();
            
            const gallery = document.getElementById('gallery');
            const imageCards = gallery.getElementsByClassName('image-card');
            for (let i = 0; i < imageCards.length; i++) {
                imageCards[i].classList.remove('selected');
                const checkbox = imageCards[i].querySelector('.image-checkbox');
                if (checkbox) checkbox.checked = false;
            }
            
            showMessage('✅ Đã bỏ chọn tất cả ảnh', 'success');
        }

        async function downloadSelectedOriginalImages() {
            if (selectedImages.size === 0) {
                showMessage('⚠️  Vui lòng chọn ít nhất một ảnh để tải xuống', 'warning');
                return;
            }
            
            const imagesToDownload = Array.from(selectedImages).map(i => images[i]);
            
            if (imagesToDownload.length > 10) {
                showMessage(`⚠️  Tối đa 10 ảnh/lần để đảm bảo tốc độ.`, 'warning');
                return;
            }
            
            showProgressOverlay(`Đang tải ${imagesToDownload.length} ảnh...`);
            
            const selectedIndices = Array.from(selectedImages);
            for (let i = 0; i < selectedIndices.length; i++) {
                const percentage = Math.round(((i + 1) / selectedIndices.length) * 100);
                updateProgress(percentage, `Đang tải ảnh ${i + 1}/${selectedIndices.length}`);
                
                await downloadOriginalQualityImage(selectedIndices[i]);
                
                // Chờ một chút giữa các lần tải để tránh bị chặn
                if (i < selectedIndices.length - 1) {
                    await new Promise(resolve => setTimeout(resolve, 500));
                }
            }
            
            hideProgressOverlay();
            showMessage(`✅ Đã tải xong ${selectedIndices.length} ảnh`, 'success');
        }

        async function downloadAllOriginalImages() {
            if (images.length === 0) {
                showMessage('⚠️  Không có ảnh nào để tải xuống', 'warning');
                return;
            }
            
            if (images.length > 10) {
                showMessage(`⚠️  Tối đa 10 ảnh/lần để đảm bảo tốc độ.`, 'warning');
                return;
            }
            
            selectAllImages();
            
            showProgressOverlay(`Đang tải ${images.length} ảnh...`);
            
            // Tải tất cả ảnh tuần tự
            for (let i = 0; i < images.length; i++) {
                const percentage = Math.round(((i + 1) / images.length) * 100);
                updateProgress(percentage, `Đang tải ảnh ${i + 1}/${images.length}`);
                
                await downloadOriginalQualityImage(i);
                
                // Chờ một chút giữa các lần tải
                if (i < images.length - 1) {
                    await new Promise(resolve => setTimeout(resolve, 500));
                }
            }
            
            hideProgressOverlay();
            showMessage(`✅ Đã tải xong ${images.length} ảnh`, 'success');
        }
    </script>
</body>
</html>
